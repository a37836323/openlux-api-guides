---
layout: default
title: "GitLab CI/CD 里的 Claude Code 怎么接入 Claude 中转 API：ANTHROPIC_BASE_URL、masked 变量与模型设置，报 Not logged in、401 怎么办"
description: "在 GitLab CI/CD 流水线里让 Claude Code 走 Claude 中转 API：ANTHROPIC_API_KEY 存成 masked 变量，ANTHROPIC_BASE_URL 不带 /v1，先用 curl 作业验证，再加只读的合并请求审查作业，并排查 Not logged in、401、404 和变量优先级问题。"
permalink: /news/claude-code-gitlab-ci-cd-relay-api-setup/
date: 2026-12-23
---

> 更新日期：2026-12-23 · 一手来源：[Claude Code GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd)

# GitLab CI/CD 里的 Claude Code 怎么接入 Claude 中转 API：ANTHROPIC_BASE_URL、masked 变量与模型设置，报 Not logged in、401 怎么办

先说结论：在 GitLab 流水线里跑 Claude Code，接中转只要改两处。令牌放进 **Settings → CI/CD → Variables**，变量名用 `ANTHROPIC_API_KEY`，设成 masked；中转地址写在 `.gitlab-ci.yml` 的 `variables` 里：`ANTHROPIC_BASE_URL: "https://api.openlux.ai"`，**不带 `/v1`**。作业里照常用 `claude -p "..."` 调用，不需要 `/login`。

本文依据 Claude Code 官方的 [GitLab CI/CD 文档](https://code.claude.com/docs/en/gitlab-ci-cd)、[网关接入文档](https://code.claude.com/docs/en/llm-gateway-connect)和 GitLab 官方的 [CI/CD 变量文档](https://docs.gitlab.com/ci/variables/)。示例由这些文档里的写法组合而成，没有在真实流水线上跑过，合并前请先在测试项目里试一次。

## 适用范围和前提

| 项目 | 要求 | 出处 |
|---|---|---|
| 集成状态 | 官方标注为 beta，由 GitLab 维护，写法可能变化 | Claude Code GitLab 文档 |
| Runner 系统 | 用 Alpine 镜像要 3.19 以上，并先装 `bash`、`curl`；内存 4 GB 以上 | Claude Code 安装文档 |
| Runner 网络 | 能访问 `claude.ai`、`downloads.claude.ai`（安装）和 `api.openlux.ai`（请求模型） | 网络要求文档、OpenLux 接入说明 |
| GitLab 权限 | 添加项目变量需要 Maintainer 角色 | GitLab 变量文档 |
| 模型 | 只接 Claude 模型；官方不支持通过网关把 Claude Code 接到非 Claude 模型 | 网关说明 |

令牌在 OpenLux 控制台「令牌」页创建：`https://www.openlux.ai/console/token`。建议给 CI 单独建一个，出问题时可以单独停用。

## 第一步：把令牌存成 masked 变量

进入项目的 **Settings → CI/CD → Variables → Add variable**：

- **Key**：`ANTHROPIC_API_KEY`
- **Value**：OpenLux 令牌。遮蔽要求值是单行、没有空格、至少 8 个字符，复制时别带上换行。
- **Visibility**：选 Masked，或 Masked and hidden（保存后界面上不能再查看）。
- **Expand variable reference**：不勾。
- **Protect variable**：先想清楚再勾。勾上后，变量默认只给受保护分支和受保护标签的流水线用，普通功能分支的合并请求读不到，作业就会报没有登录。

为什么用 `ANTHROPIC_API_KEY`，而不是本机常用的 `ANTHROPIC_AUTH_TOKEN`？前者以 `x-api-key` 请求头发送，OpenLux 的 `/v1/messages` 两种请求头都接受；官方写明 `-p` 模式下只要有这个变量就会使用，不会弹确认；后面要用的 `--bare` 模式，官方文档写的也是设置它。两个变量不要同时设，否则生效的是 `ANTHROPIC_AUTH_TOKEN`。

不要把令牌写进 `.gitlab-ci.yml` 或仓库里的 `.claude/settings.json`，能看到仓库的人都能看到它。

## 第二步：先跑一个只验证地址和令牌的作业

先不装 Claude Code，用官方网关文档里的 1 token 请求测通，失败时就能确定问题出在地址、令牌或网络：

```yaml
check-gateway:
  image: node:24-alpine3.21
  rules:
    - if: '$CI_PIPELINE_SOURCE == "web"'
  variables:
    ANTHROPIC_BASE_URL: "https://api.openlux.ai"
  before_script:
    - apk add --no-cache curl
  script:
    - |
      curl -sS -w '\n%{http_code}\n' -X POST "$ANTHROPIC_BASE_URL/v1/messages" \
        -H "x-api-key: $ANTHROPIC_API_KEY" \
        -H "anthropic-version: 2023-06-01" \
        -H "content-type: application/json" \
        -d '{"model": "claude-sonnet-5-5", "max_tokens": 1, "messages": [{"role": "user", "content": "."}]}'
```

在 GitLab 的流水线页面手动新建一次流水线来触发它，然后**看日志内容，不要只看作业是不是绿色**：这条 curl 收到 401 也会正常退出。

- 返回以 `{"id":"msg_` 开头的 JSON，状态码 200：地址和令牌都对。
- 401：令牌没传进来或不对，看后面的排错表。
- 提示模型不存在：鉴权已经过了，换成在售的模型 ID。

## 第三步：加一个只读的合并请求审查作业

下面的作业把合并请求的改动交给 Claude 审查，结果打印在作业日志里，不改代码、不发评论：

```yaml
claude-review:
  image: node:24-alpine3.21
  timeout: 15m
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
  variables:
    GIT_DEPTH: "1"
    ANTHROPIC_BASE_URL: "https://api.openlux.ai"
    ANTHROPIC_MODEL: "claude-sonnet-5-5"
  before_script:
    - apk add --no-cache git curl bash
    - curl -fsSL https://claude.ai/install.sh | bash
    - export PATH="$HOME/.local/bin:$PATH"
    - claude --version
  script:
    - git fetch --depth=1 origin "$CI_MERGE_REQUEST_DIFF_BASE_SHA"
    - git diff "$CI_MERGE_REQUEST_DIFF_BASE_SHA..$CI_COMMIT_SHA" > mr.diff
    - >
      claude --bare
      -p "标准输入是一个合并请求的 diff。请用中文列出可能的缺陷，注明文件和行号；没有问题就直接说没有。"
      --tools "Read"
      --permission-mode dontAsk
      --max-turns 10
      < mr.diff
```

几个关键点：

- **PATH 那行不能省**：官方示例注明，安装程序把 `claude` 放在 `~/.local/bin`，这个镜像的 PATH 里没有它。
- **`--bare`**：跳过仓库里的 hooks、MCP 服务器和 `CLAUDE.md`。不加它时，`claude -p` 会直接运行项目 `.claude/settings.json` 里的 hooks，没有信任确认。想让审查遵守 `CLAUDE.md`，加 `--append-system-prompt-file CLAUDE.md`。
- **`--tools "Read"` 加 `dontAsk`**：内置工具只留读文件，需要批准的调用一律拒绝。
- **`--max-turns` 和 `timeout`**：官方建议用它们控制用量和作业时长。
- **diff 大小**：从标准输入传内容，上限是 10 MB。
- **合并结果流水线**：GitLab 说明 `CI_MERGE_REQUEST_DIFF_BASE_SHA` 在这类流水线里会带进别的合并请求的改动；启用了它的项目，审查范围可能偏大。

如果要让 Claude 改代码、开合并请求，用官方 GitLab 文档的完整示例，它带 `--permission-mode acceptEdits` 和 `--allowedTools "Bash Read Edit Write mcp__gitlab"`。接中转时同样只加 `ANTHROPIC_BASE_URL` 和模型，其他不变；写评论和开合并请求还要 `CI_JOB_TOKEN` 有足够权限，或者另配 `api` 范围的项目访问令牌。

## 模型怎么设，变量以谁为准

模型 ID 要和 OpenLux 价格页在售列表一致，例如 `claude-opus-5-5`、`claude-sonnet-5-5`、`claude-haiku-5-5`。可以用 `ANTHROPIC_MODEL`，也可以在命令里加 `--model`，后者优先。用 Opus 5.6 或 Sonnet 5.6 时，官方要求 Claude Code 是 v2.1.354 或更高，所以示例里先打印了版本号。

地址或模型改了不生效，按这个顺序查：

1. **GitLab 一侧**：项目变量、群组变量的优先级高于 `.gitlab-ci.yml` 里的 `variables`。界面里如果也建了 `ANTHROPIC_BASE_URL`，生效的是界面里的值。
2. **Claude Code 一侧**：设置文件的 `env` 块会盖过环境变量，`--bare` 也照样读设置文件。检查仓库的 `.claude/settings.json` 里有没有写别的地址。

## 常见报错怎么改

| 日志里看到的 | 常见原因 | 怎么改 |
|---|---|---|
| `Not logged in · Please run /login` | 作业里没有 `ANTHROPIC_API_KEY`：变量名写错，或勾了 Protect 而当前分支不受保护 | 核对变量名；取消 Protect，或按下一节放行。CI 里不要去跑 `/login` |
| `Invalid API key · Fix external API key` | 令牌写错或已删除；后面若跟着 `contains a line break`，是值里带了换行，请求没发出去 | 重新复制令牌，保存成单行 |
| 401，内容是 `Invalid token` | 请求到了 OpenLux，但令牌无效 | 到控制台「令牌」页核对，必要时新建 |
| 404 `Invalid URL (POST /v1/v1/messages)` | `ANTHROPIC_BASE_URL` 多写了 `/v1` | 改成 `https://api.openlux.ai` |
| `There's an issue with the selected model` | 模型 ID 不在售或写错 | 改 `ANTHROPIC_MODEL` 或 `--model` |
| 安装时报 `not found`，或 `claude: not found` | Alpine 没装 `bash`、`curl`；或没有把 `~/.local/bin` 加进 PATH | 补上 `apk add` 和 `export PATH` 两行 |
| `ConnectionRefused`、`ENOTFOUND` | Runner 出不了网，或域名解析失败 | 让管理员放行上文的域名，用第二步的作业复测 |

内网 Runner 只放行了中转地址时，可以再加 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC: "1"`，关掉版本检查、遥测这类不经过网关的请求；安装用的域名仍然要放行，或者提前把 Claude Code 装进自己的镜像。

## 令牌安全：合并请求和 fork 要特别小心

- **masked 不等于防泄漏**。GitLab 文档写明，遮蔽不能保证拦住恶意用户；能改 `.gitlab-ci.yml` 的人，可以写一个作业把变量发出去。
- **fork 来的合并请求**：默认读不到父项目的变量；但有人在父项目里为它运行流水线后，变量就都可用了。先看完改动，尤其是 `.gitlab-ci.yml`，再点运行。
- **想保留 Protect**：GitLab 18.1 起，项目的 CI/CD 设置里可以允许合并请求流水线访问受保护变量，但要求源分支和目标分支都受保护、同属一个项目，且触发人对目标分支有推送或合并权限。
- **外部内容当数据看**：diff、issue 和评论里可能夹带给 Claude 的指令。给了 `Bash` 和写权限的作业，只让可信的人触发，产出的合并请求照常人工审查。

## 自查清单

1. `ANTHROPIC_API_KEY` 在项目变量里，已遮蔽、单行，Protect 是否勾选与触发分支相符。
2. `ANTHROPIC_BASE_URL` 是 `https://api.openlux.ai`，没有 `/v1`，界面变量和设置文件里没有另一个值。
3. `check-gateway` 日志里是 200 和 `{"id":"msg_` 开头的 JSON。
4. `claude --version` 能打印版本号，审查作业日志里有 Claude 的回答，而不是登录提示。

还没有令牌的话，可以先[注册 OpenLux 账号](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-code-gitlab-ci-cd-relay-api-setup&utm_content=footer)，在控制台「令牌」页创建后按上面的步骤配置。

## 同专题文章

- [Claude Code 在 Dev Container / Docker 里怎么接入 Claude 中转 API：containerEnv、令牌传入与防火墙放行，报连不上、401 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-code-devcontainer-docker-relay-api-setup/)
- [Claude Code 团队怎么统一接入 Claude 中转 API：managed-settings.json 下发 Base URL、每人一个 Key，不生效怎么查](https://a37836323.github.io/openlux-api-guides/news/claude-code-team-managed-settings-relay-api-rollout/)
- [Claude Code 报 400「tools.N.custom.input_schema: JSON schema is invalid」怎么办：找出出问题的 MCP 工具，修 input_schema 或先停用服务器](https://a37836323.github.io/openlux-api-guides/news/claude-code-400-tool-input-schema-invalid-mcp-fix/)
- [Claude Code 报「Prompt is too long」「Context limit reached」怎么办：/context 查占用、/compact 压缩与中转模型的上下文窗口设置](https://a37836323.github.io/openlux-api-guides/news/claude-code-prompt-is-too-long-context-limit-fix/)
- [Claude Code 走中转报 429、Repeated 529 Overloaded 或一直 Retrying 怎么办：限流、过载与重试变量逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-429-529-overloaded-retry-fix/)
- [Claude Code 走中转报 401、Invalid API key 或一直让你 /login 怎么办：AUTH_TOKEN 与 API_KEY 怎么选、凭据优先级与 /status 排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-401-invalid-api-key-fix/)

[查看「Claude Code 接入与报错」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-code/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
