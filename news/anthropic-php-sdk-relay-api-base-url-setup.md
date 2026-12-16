---
layout: default
title: "Anthropic PHP SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办"
description: "用官方 Anthropic PHP SDK（Composer 包 anthropic-ai/sdk，1.x 使用 API 版本 2026-10-21）接 Claude 中转 API：baseUrl 或 ANTHROPIC_BASE_URL 不带 /v1，apiKey / authToken 设置，模型 ID 直接写字符串，/v1/models 验证，以及 401、404、凭据优先级、超时重试的排查。"
permalink: /news/anthropic-php-sdk-relay-api-base-url-setup/
date: 2026-12-17
---

> 更新日期：2026-12-17 · 一手来源：[Anthropic PHP SDK](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/php)

# Anthropic PHP SDK 怎么接入 Claude 中转 API：baseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办

用官方 PHP 库（Composer 包 `anthropic-ai/sdk`）调 Claude 时，接中转 API 只要改两处：把 `baseUrl`（环境变量 `ANTHROPIC_BASE_URL`）指到中转地址，**不要带 `/v1`**；把 Key 换成中转平台的令牌（`apiKey:` / `ANTHROPIC_API_KEY`，或 `authToken:` / `ANTHROPIC_AUTH_TOKEN`）。`$client->messages->create(...)`、`$client->messages->createStream(...)` 这些调用都不用改。最常见的坑有三个：地址多写了 `/v1`（报 404）、代码或环境里还残留着官方 Key、模型名只会写 `Model::CLAUDE_OPUS_5_5` 这类常量（中转平台的模型 ID 可以直接写字符串）。

本文依据 Anthropic 官方材料：[PHP SDK 文档（platform.claude.com）](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/php)、[Claude API errors](https://platform.claude.com/docs/en/api/errors)（「SDK error types」的 PHP 一栏），以及官方仓库 [anthropic-sdk-php](https://github.com/anthropics/anthropic-sdk-php) 里 `Anthropic\Client` 构造方法的源码（`baseUrl` 参数和 `ANTHROPIC_BASE_URL` 只写在源码里，官方文档页没有单列）。核对时 GitHub 上最新版本是 v1.21.0（2026-12-14 发布）。

## 先看结论：要改哪几处

| 配置项 | 构造参数 | 环境变量 | 官方默认值 | 对接 OpenLux 填什么 |
|---|---|---|---|---|
| 地址 | `baseUrl:` | `ANTHROPIC_BASE_URL` | `https://api.anthropic.com` | `https://api.openlux.ai`（不带 `/v1`） |
| Key | `apiKey:` | `ANTHROPIC_API_KEY` | 无 | 在 OpenLux 控制台「令牌」页创建的令牌 |
| 令牌（二选一） | `authToken:` | `ANTHROPIC_AUTH_TOKEN` | 无 | 同上，和 `apiKey:` 只留一个 |
| 模型 | `model:` | — | — | 价格页在售、且支持 anthropic 接口的模型 ID |

为什么不带 `/v1`：源码里 `baseUrl` 的默认值 `https://api.anthropic.com` 只到域名，模型列表的请求路径写的是 `v1/models`，Messages 同样由 SDK 自己拼上 `v1/messages`。所以中转地址也只填到域名；填成 `https://api.openlux.ai/v1`，请求就变成 `/v1/v1/messages`，OpenLux 网关会返回 404 `Invalid URL (POST /v1/v1/messages)`。

`baseUrl` 的取值顺序（按源码）：构造参数 `baseUrl:` > 环境变量 `ANTHROPIC_BASE_URL`（空字符串按未设置处理）> 配置档（profile）凭据里带的地址 > 默认的 `https://api.anthropic.com`。也就是说，代码里写死了地址，环境变量就不起作用。

## 准备：PHP 版本、安装、令牌和模型

1. **PHP 版本**：官方要求 PHP 8.1.0 或更高。
2. **安装**：SDK 走 PSR-18 发请求，会自动发现已安装的 HTTP 客户端。官方推荐装 Guzzle，因为 SDK 会自动把它配置成支持流式输出：`composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7"`。
3. **API 版本**：官方说明每个大版本固定使用发布时的 API 版本，1.0.0 是第一个使用 `2026-10-21` 的版本。还在用 0.x 的项目，升级前先看官方的迁移说明。
4. **令牌**：在 OpenLux 控制台令牌页 `https://www.openlux.ai/console/token` 创建，放进环境变量或 `.env` 这类不进仓库的配置里，不要写进代码或提交到仓库。
5. **模型**：只能填 OpenLux 价格接口 `https://www.openlux.ai/api/pricing_new` 里在售的模型 ID，并且该模型的 `supported_endpoint_types` 要包含 `anthropic`，否则不能走 `/v1/messages`。

下面是 2026-12-17 价格接口里的部分 Claude 模型，以价格页实时显示为准：

| 模型 ID | 支持的接口 | 能否用 Anthropic PHP SDK |
|---|---|---|
| `claude-opus-5-5` | anthropic、openai、gemini | 可以 |
| `claude-sonnet-5-5` | anthropic、openai、gemini | 可以 |
| `claude-haiku-5-5` | anthropic、openai | 可以 |
| `claude-fable-5-2` | anthropic、openai | 可以 |

## 方法一：只用环境变量，代码写 new Client()

不传凭据参数的 `new Client()` 会读取 `ANTHROPIC_API_KEY`（没有时读 `ANTHROPIC_AUTH_TOKEN`）和 `ANTHROPIC_BASE_URL`。macOS / Linux 下：

```bash
export ANTHROPIC_BASE_URL="https://api.openlux.ai"
export ANTHROPIC_API_KEY="你的 OpenLux 令牌"
```

代码保持官方写法，只把模型换成价格页上的 ID：

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use Anthropic\Client;

$client = new Client();

$message = $client->messages->create(
    maxTokens: 1024,
    messages: [['role' => 'user', 'content' => '用一句话介绍你自己。']],
    model: 'claude-sonnet-5-5',
);

foreach ($message->content as $block) {
    if ($block->type === 'text') {
        echo $block->text, PHP_EOL;
    }
}
```

**模型名为什么能写字符串**：官方文档的示例同时出现了 `model: 'claude-opus-5-5'` 和 `model: Model::CLAUDE_OPUS_5_5` 两种写法。中转平台的模型 ID 不一定都有对应常量，照抄价格页上的 ID 更省事。注意这个 SDK 用的是 PHP 命名参数，带默认值的参数要按名字传（官方原话），所以写成 `maxTokens:`、`messages:`、`model:`，而不是 API 里的 `max_tokens`。

## 方法二：在代码里传 baseUrl 和 apiKey

一个进程要同时连多个地址，或者 PHP-FPM、队列进程拿不到你终端里设的环境变量时，在构造客户端时传参数：

```php
use Anthropic\Client;
use Anthropic\RequestOptions;

$client = new Client(
    apiKey: getenv('OPENLUX_API_KEY') ?: '',
    baseUrl: 'https://api.openlux.ai',
    requestOptions: RequestOptions::with(timeout: 120, maxRetries: 2),
);
```

几条官方说明值得注意：

- **凭据参数只能传一个**：源码里 `apiKey:`、`authToken:`、`credentials:` 同时传两个以上，会抛 `InvalidArgumentException`（`Pass at most one of apiKey, authToken, or credentials`）。
- **超时**：官方说明非流式请求默认 10 分钟超时，`timeout` 单位是秒；流式请求开始后 5 分钟收不到数据就失败，可用 `streamIdleTimeout` 调整。源码注释补充：这两项只对 SDK 自动发现的 Guzzle 或 Symfony 客户端生效，自己传了 `transporter` 的话要在那个客户端上设超时。
- **重试**：默认重试 2 次（共 3 次尝试），对连接错误、超时、408、409、429 和 5xx 重试；响应带 `x-should-retry` 头时按它来，等待时间优先按 `retry-after`。用 `maxRetries` 改，设为 0 关闭。

## 设了 Key 还报 401：先查凭据从哪来

按源码，构造方法里没传任何凭据参数时，SDK 依次看：`ANTHROPIC_API_KEY`，再看 `ANTHROPIC_AUTH_TOKEN`；两个都设了，用 `ANTHROPIC_API_KEY` 并在错误日志里打一行警告；两个都没有，才去找配置档（profile）或联合身份凭据。代码里传了凭据参数，就完全不看环境变量。排查时按下面的顺序看：

| 检查项 | 怎么看 | 对接中转时要注意 |
|---|---|---|
| 代码里是否又传了 `apiKey:`、`authToken:`、`baseUrl:` | 搜索项目和框架配置里构造 `Client` 的地方 | 代码里的值优先于环境变量，残留的官方 Key 或地址是常见原因 |
| 环境变量有没有进到进程 | 在代码里判断 `getenv('ANTHROPIC_BASE_URL')` 是否为空（不要打印 Key 本身） | PHP-FPM、Supervisor、systemd、Docker 启动的进程不一定继承你终端里设的变量 |
| 同时设了两种令牌变量 | 看 PHP 错误日志里有没有 `ANTHROPIC_API_KEY and ANTHROPIC_AUTH_TOKEN are both set` | 实际用的是 `ANTHROPIC_API_KEY`，建议只留一个 |
| 两个变量都没设 | 看本机有没有登录过 `ant` CLI 或配过 profile | SDK 会去用这些官方凭据，请求可能根本没带 OpenLux 令牌 |

按源码，`apiKey:` 和 `authToken:` 在这个 SDK 里都是以 `Authorization: Bearer` 请求头发出的。OpenLux 的 `/v1/messages` 同时接受 `x-api-key` 和 `Authorization: Bearer`，所以令牌放哪个参数都能鉴权，关键是确保实际生效的是 OpenLux 的令牌。

## 验证：先查模型列表，再发一条最小请求

第一步，用同一个令牌请求模型列表。能列出模型，就说明地址和令牌都对：

```bash
curl https://api.openlux.ai/v1/models -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

也可以直接用 SDK 列出来（列表接口是分页的，`pagingEachItem()` 会自动翻页）：

```php
foreach ($client->models->list()->pagingEachItem() as $model) {
    echo $model->id, PHP_EOL;
}
```

第二步，运行方法一的代码。终端打印出模型的回答，且没有抛出 `AuthenticationException`、`NotFoundException`，就算接通。之后再加流式输出（`createStream(...)` 后 `foreach` 读事件）、工具调用等功能时逐个单独验证。流式输出如果总是等到最后才一次性出来，官方说明这是 HTTP 客户端在缓冲整个响应，装 Guzzle 或通过 `streamingTransporter` 传一个支持流式的客户端即可。

要看请求 ID，错误时用异常对象的 `getRequestID()`；成功时官方示例用 `$client->messages->raw->create(...)` 拿到原始响应，再 `getHeaderLine('request-id')`。向中转平台反馈问题时带上请求 ID 更好查。

## 常见报错对照

异常类在 `Anthropic\Core\Exceptions` 命名空间里，按 HTTP 状态码分。子类会被父类捕获，所以 `catch` 时把窄的写在前面：

| 现象 | 原因 | 改法 |
|---|---|---|
| `AuthenticationException`，401 `Invalid token (request id: ...)` | 令牌错了、没带，或生效的是别处的旧 Key | 换成 OpenLux 令牌，按上一节查凭据来源，再用 `/v1/models` 验证 |
| `NotFoundException`，404 `Invalid URL (POST /v1/v1/messages)` | `baseUrl` 多写了 `/v1` | 只填 `https://api.openlux.ai` |
| 提示模型不存在或不可用 | 模型 ID 写错、已下架，或该模型不支持 anthropic 接口 | 对照价格页的模型 ID 和 `supported_endpoint_types` |
| `PermissionDeniedException`（403） | Key 没有使用指定资源的权限 | 看报错信息里提到的资源或模型，换一个有权限的令牌或模型再试 |
| `RateLimitException`（429）、`OverloadedException`（529）、`InternalServerException`（5xx） | 限流、服务繁忙或服务端错误 | SDK 默认会自动重试 2 次；仍失败就降低并发、稍后再试 |
| `APIConnectionException` | 连不上或客户端超时：地址写错、DNS、代理或证书问题 | 检查 `baseUrl` 拼写；官方说明用 `getPrevious()` 取底层异常看具体原因 |
| 构造 `Client` 时报 `No PSR-18 HTTP client or PSR-17 factory found` | 项目里没有可用的 PSR-18 客户端 | 按官方安装命令一起装 `guzzlehttp/guzzle:^7` |

想统一处理，可以 `catch (APIStatusException $e)`（所有错误响应和流里的错误事件），再看它的 `status`；没有单独类的状态码（例如 402），官方也建议这样处理：

```php
use Anthropic\Core\Exceptions\APIConnectionException;
use Anthropic\Core\Exceptions\APIStatusException;
use Anthropic\Core\Exceptions\AuthenticationException;

try {
    $message = $client->messages->create(
        maxTokens: 256,
        messages: [['role' => 'user', 'content' => 'ping']],
        model: 'claude-haiku-5-5',
    );
} catch (AuthenticationException $e) {
    error_log('401，检查令牌：' . $e->getRequestID());
} catch (APIStatusException $e) {
    error_log('HTTP ' . $e->status . '：' . $e->getRequestID());
} catch (APIConnectionException $e) {
    error_log('连接失败：' . $e->getPrevious()?->getMessage());
}
```

另外，官方错误页提醒：流式输出中途服务端断开时，流可能直接结束而不抛异常，要检查是否收到了 `message_stop` 事件；用 Guzzle 7 时连接被重置会抛 PHP 自带的 `\RuntimeException`。`maxTokens` 设得大、又走网络较长的中转链路时，优先用流式，并做好这项检查。

401 的报错原文和 `/v1/v1/messages` 的 404 原文来自 OpenLux 网关；异常类名和捕获规则来自官方 Claude API errors 页「SDK error types」的 PHP 一栏；安装、版本、重试、超时和流式说明来自官方 PHP SDK 文档；`baseUrl` 的默认值和取值顺序、环境变量读取顺序、凭据参数互斥、鉴权头写法来自官方仓库源码。

## 开通 OpenLux

需要一个提供 Anthropic Messages 接口的 Claude 中转地址，可以在这里注册：[注册 OpenLux](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=anthropic-php-sdk-relay-api-base-url-setup&utm_content=footer)。注册后在控制台令牌页创建令牌，按上面的步骤填入即可。

## 同专题文章

- [Anthropic Ruby SDK 怎么接入 Claude 中转 API：base_url、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-ruby-sdk-relay-api-base-url-setup/)
- [Anthropic C# SDK 怎么接入 Claude 中转 API：BaseUrl、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-csharp-sdk-relay-api-base-url-setup/)
- [Claude API 返回 stop_reason: refusal、content 为空或只出一半怎么办：看 stop_details.category，换模型重试或改提示词](https://a37836323.github.io/openlux-api-guides/news/claude-api-stop-reason-refusal-fallback-fix/)
- [Claude Compliance API 删除项目会连带删 remote sessions 吗？自动化删除前怎么避免聊天数据丢失](https://a37836323.github.io/openlux-api-guides/news/claude-compliance-api-delete-project-remote-sessions/)
- [Anthropic Go SDK 怎么接入 Claude 中转 API：option.WithBaseURL、ANTHROPIC_BASE_URL、Key 与模型设置，报 401、404 怎么办](https://a37836323.github.io/openlux-api-guides/news/anthropic-go-sdk-relay-api-base-url-setup/)
- [Claude Message Batch 为什么产生大量 `anthropic.messages.create` spans，怎么针对单个 batch 关闭？](https://a37836323.github.io/openlux-api-guides/news/claude-message-batch-opentelemetry-traceparent-disable-spans/)

[查看「Claude API 报错与迁移」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-api/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
