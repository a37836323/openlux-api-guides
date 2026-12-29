---
layout: default
title: "Claude Analytics API 的 model 变成 null 后，成本报表集成要怎么修？"
description: "Claude 成本与用量报表的 model、product、context_window 可为空；重拉11月和12月数据并替换已存行。"
permalink: /news/claude-analytics-api-null-fields-requery-reports/
date: 2026-12-29
---

> 更新日期：2026-12-29 · 一手来源：[Claude 平台发版](https://platform.claude.com/docs/en/release-notes/overview#analytics-api-rows-without-model-or-product)

# Claude Analytics API 的 model 变成 null 后，成本报表集成要怎么修？

先给结论：把 `model`、`product`、`context_window` 三个字段改成可空，把旧值 `"no-model"` 和 `null` 当成同一类；然后重新请求 **2026 年 11 月和 12 月**的数据，按日期范围**整段替换**已保存的行，不要合并。替换后总额变高，官方说明那不是新增收费。

依据是 Anthropic 2026 年 12 月 22 日的[平台更新日志](https://platform.claude.com/docs/en/release-notes/overview#analytics-api-rows-without-model-or-product)和 [Analytics API 文档](https://platform.claude.com/docs/en/manage-claude/analytics-api#working-with-the-api)。本文适合维护 Claude Enterprise 成本看板、财务导出或数仓同步的人。文中的 Python 代码只用构造数据在本地 SQLite 上跑过，没有用真实密钥调用接口。成本和用量接口面向按用量计费的 Enterprise 方案；按席位计费的方案，报表只反映用量额度（usage credits）部分。

## 这次到底变了什么

更新日志写了两件事：

1. Claude Enterprise 的成本和用量报表，从 **2026 年 11 月 1 日（UTC）**的数据起，`model`、`product`、`context_window` 可能是 `null`。涉及 Usage and Cost Analytics API（`/v1/organizations/analytics/usage` 和 `/cost`）以及 Claude Enterprise Analytics API（`usage_report`、`cost_report` 等旧报表接口，仍受支持）。
2. 这些报表现在会在月内就显示一部分成本，以前要等月份结束才显示。所以 11 月、12 月的总额可能比你早先保存的高。官方要求重新请求这两个月，并替换已保存的行。

## 先分清：这个 null 是正常的，还是没分组

看到 `null` 先查请求参数。[官方对结果格式的说明](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api#how-results-are-shaped)是：**没有写进 `group_by[]` 的维度，本来就一律返回 `null`**。

| 看到的现象 | 含义 | 怎么处理 |
|---|---|---|
| 每一行的 `model` 都是 `null` | 请求里多半没有 `group_by[]=model` | 补上分组参数再请求 |
| 按 `model` 分组，个别行是 `null` | 这笔用量或成本不归属某个模型，例如代码执行、部分固定费用 | 保留，单独归一组 |
| `model` 是 `"no-model"` | 11 月 1 日（UTC）之前的部分行用这个写法 | 和 `null` 当同一类 |
| 按 `product` 分组，个别行是 `null` | 没归到已知产品，其中可能有最近几小时的数据 | 先保留，过后重拉 |
| 按 `context_window` 分组，个别行是 `null` | 没有上下文窗口档位，例如代码执行 | 保留，不要填默认档位 |

`product` 的空值要特别留意：官方说，最近几小时的部分用量和成本会先落在 `product: null` 的行里，**之后的数据刷新会补上产品**，有对应用户的也会补上用户。在补上之前，`user_usage_report` 和 `user_cost_report` 不包含这部分，所以按用户加总会比组织总额少。

## 为什么必须替换，不能合并

假设昨天拉到一行 `product: null`、金额 500 美分，今天刷新后这笔钱归到了 `chat`。如果你按「日期 + 模型 + 产品」合并写入，旧的 `null` 行还在，新的 `chat` 行又加进来，同一笔钱就算了两次。官方文档也因此要求：重新请求最近几天的数据时，用替换，不要合并。

还有一个数据库层面的坑：很多人靠 `UNIQUE` 约束加 upsert 去重，但 PostgreSQL 和 SQLite 的 `UNIQUE` 约束默认不把两个 `NULL` 当成相等（见 [PostgreSQL 文档](https://www.postgresql.org/docs/current/ddl-constraints.html)，其他数据库可能不同）。维度列里一旦有 `NULL`，upsert 可能匹配不到旧行，每跑一次就多插一行。按日期范围先删后插可以同时避开这两个问题。

## 第一步：先改字段和下游，再重拉

顺序不要反，否则重拉时任务会报错，或者悄悄丢行。逐项检查：

- **解析层**：三个字段的类型改成「字符串或空」，枚举不要因为空值抛错。
- **数据表**：去掉这三列的 `NOT NULL`；如果它们在主键里，改用日期范围替换，不再靠主键去重。
- **关联**：和模型表、产品表的 `INNER JOIN` 改成 `LEFT JOIN`，否则空值行的金额会消失。
- **过滤**：查找 `WHERE model IS NOT NULL` 和 `model <> 'no-model'`。后一种在 SQL 里也会把 `NULL` 行一起过滤掉。
- **展示**：在报表层显示为「未归属模型」「未归属产品」，不要把这几个字写回原始表，更不要猜一个具体模型填进去。

## 第二步：重新请求 11 月和 12 月

用新接口按天拉 11 月成本，写法如下。请求头、分组参数和时间参数都来自官方文档：

```bash
curl --globoff "https://api.anthropic.com/v1/organizations/analytics/cost?\
starting_at=2026-11-01T00:00:00Z&\
ending_at=2026-12-01T00:00:00Z&\
time_bucket_width=1d&\
order_by=time&\
group_by[]=model&\
group_by[]=product&\
group_by[]=context_window" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: analytics-usage-cost-2026-08-24" \
  -H "x-api-key: $ANTHROPIC_API_KEY"
```

几个容易出错的地方：

- 这里要用 Claude Enterprise 组织自己的 Analytics API key（在 claude.ai 的 API 设置页创建，带 `read:analytics` 权限，只有主所有者能建），普通的模型调用密钥不行。
- 单次请求最多跨 31 天，11 月和 12 月分两次请求。设了 `time_bucket_width` 就必须写 `ending_at`。
- 有下一页时，把 `next_page` 的值作为 `page` 参数传回去，其他参数保持不变；中途改参数会返回 400。游标在数据刷新后可能过期并返回 410，这时要从第一页重新拉。
- `amount` 是以**美分**为单位的十进制字符串，`"41280.000000"` 等于 412.80 美元。用 Decimal 解析，不要用浮点数。
- 如果还在用旧的 `cost_report`，它每个时间段最多返回前 100 个分组，拿它和新接口对账会有差额。迁移写法见[旧报表接口迁移说明](https://a37836323.github.io/openlux-api-guides/news/claude-usage-cost-analytics-api-migration/)。

## 第三步：按日期范围整段替换

先把所有分页拉完，再在一个事务里删旧插新。下面是最小写法，表里只放按天成本：

```python
from decimal import Decimal

def clean(value):
    return None if value in (None, "no-model") else value

def replace_range(conn, rows, start, end):
    new_rows = []
    for row in rows:
        if not start <= row["starting_at"] < end:
            raise ValueError("行日期超出替换范围: " + row["starting_at"])
        group = row["group"]
        new_rows.append((
            row["starting_at"],
            clean(group["model"]),
            group["product"],
            group["context_window"],
            str(Decimal(row["cost"]["amount"])),
        ))
    if not new_rows:
        raise ValueError("没有新数据，不删除旧行")
    with conn:
        conn.execute(
            "DELETE FROM daily_cost WHERE day >= ? AND day < ?", (start, end))
        conn.executemany(
            "INSERT INTO daily_cost VALUES (?, ?, ?, ?, ?)", new_rows)
    return sum(Decimal(r[4]) for r in new_rows)
```

`start` 和 `end` 要与请求里的 `starting_at`、`ending_at` 写成同样的 UTC 格式，比如 `2026-11-01T00:00:00Z`。函数遇到空结果会停下，防止一次失败的请求把旧数据删光。执行前先备份旧表，方便财务解释差异。

## 怎么确认修好了

1. **行没有丢**：入库行数等于各页 `data` 的行数之和。
2. **总额对得上**：同一时间范围再发一次不带 `group_by[]`、不带 `time_bucket_width` 的请求，它只返回一行总计。它应与分组行的合计一致。两次响应的 `data_refreshed_at` 不同时，先重拉再比较。
3. **空值在总额里**：「未归属」分组加上各已知模型，等于总额。
4. **重复执行不变多**：对同一批响应连续跑两次替换，行数和总额都不变。
5. **差异有记录**：保存替换前后的总额、重拉时间和 `data_refreshed_at`。

## 以后要不要继续重拉

要。官方说明数据通常在 4 小时内刷新，最长可能要 24 小时；数值之后还可能变，**没有一个日期能保证某个月的数字从此固定**。12 月还没结束时重拉的结果也不完整，月份结束后要再拉一次。

建议（官方没有规定天数）：每天滚动替换最近几天，月结前把整月再替换一遍，并在报表上标出 `data_refreshed_at`。

给财务的说明可以这样写：

> 11 月、12 月的 Claude 成本报表已按官方 12 月 22 日的更新重新拉取。新报表会在月内显示部分以前月底后才显示的成本，所以总额可能高于旧存档。官方说明这些不是新增收费。

## 常见问题

**能把 `model: null` 按最近使用的模型补上吗？** 不能。官方说明这类行本来就不归属某个模型，补上去就是错误归因。

**10 月及更早的数据也要重拉吗？** 这次更新只要求重拉 11 月和 12 月。更早的数据只需要让解析逻辑同时认得 `"no-model"`。

**`web_search_count` 之类的活动数据也变了，是同一件事吗？** 不是，那是 11 月的另一次统计修复，见[活动数据变高的说明](https://a37836323.github.io/openlux-api-guides/news/claude-enterprise-analytics-api-counts-changed/)。

## 官方来源

- 更新日志（2026-12-22）：https://platform.claude.com/docs/en/release-notes/overview#analytics-api-rows-without-model-or-product
- Analytics API 使用说明：https://platform.claude.com/docs/en/manage-claude/analytics-api#working-with-the-api
- Usage and Cost Analytics API：https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api
- 成本接口字段参考：https://platform.claude.com/docs/en/api/beta/organization/analytics/cost/list

上面的报表接口只能用 Anthropic 组织自己的密钥查询，OpenLux 的 Key 查不到你的 Claude Enterprise 账单。如果你另外需要一个调用模型的 API，可以[注册 OpenLux 并创建 API Key](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-analytics-api-null-fields-requery-reports&utm_content=footer)。

## 同专题文章

- [Claude API 代码执行报 execution_time_exceeded、output_file_too_large、unavailable 怎么办：错误码、容器过期与装不了包逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-code-execution-time-exceeded-container-expired-fix/)
- [Excel、Word、PPT、Outlook 里的 Claude 加载项怎么接入 Claude 中转 API：Gateway 地址、令牌与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-for-excel-word-outlook-relay-api-gateway-setup/)
- [Claude API 的 web_search 搜不到结果怎么办：200 响应里的 max_uses_exceeded、too_many_requests、query_too_long 与 400「未启用」逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-web-search-tool-result-error-max-uses-exceeded-fix/)
- [Claude Files API 报 400 怎么办：上传的文件不能下载、file_id 和内容块类型不匹配、文件名不合规、生成的文件拿不到](https://a37836323.github.io/openlux-api-guides/news/claude-files-api-400-not-downloadable-invalid-file-type-fix/)
- [Claude API 不调用工具、选错工具或参数类型不对怎么办：工具描述、strict、tool_choice 与并行调用逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-api-tool-not-called-wrong-parameters-fix/)
- [Claude Message Batches 结果里有 errored、expired 或下载不到结果怎么办：异步校验、24 小时过期、29 天保留与 custom_id 对应](https://a37836323.github.io/openlux-api-guides/news/claude-message-batches-errored-expired-results-fix/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
