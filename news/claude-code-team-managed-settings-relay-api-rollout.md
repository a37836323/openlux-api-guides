---
layout: default
title: "Claude Code 团队怎么统一接入 Claude 中转 API：managed-settings.json 下发 Base URL、每人一个 Key，不生效怎么查"
description: "管理员怎么用 managed-settings.json 给团队统一下发 Claude Code 的中转 API 地址：文件位置、apiKeyHelper 每人一个令牌、固定模型与地址、/status 验收，以及不生效和报错的排查。"
permalink: /news/claude-code-team-managed-settings-relay-api-rollout/
date: 2026-12-26
---

> 更新日期：2026-12-26 · 一手来源：[Claude Code Docs](https://code.claude.com/docs/en/llm-gateway-rollout)

# Claude Code 团队怎么统一接入 Claude 中转 API：managed-settings.json 下发 Base URL、每人一个 Key，不生效怎么查

先说结论：不用让每个人自己改环境变量。管理员在每台机器的系统目录放一个 `managed-settings.json`，在 `env` 里写中转地址，再用 `apiKeyHelper` 指向一条取令牌的命令，开发者打开 Claude Code 就已经接好了。接 OpenLux 时，`ANTHROPIC_BASE_URL` 填 `https://api.openlux.ai`，**不带 `/v1`**，Claude Code 会自己拼 `/v1/messages`。

令牌不要写进这个文件：它要让本机用户都能读到，写进去就等于全员共用一个 Key。

步骤和设置项名称来自 Claude Code 官方文档 [Roll out an LLM gateway for your organization](https://code.claude.com/docs/en/llm-gateway-rollout) 和 [Deploy managed settings](https://code.claude.com/docs/en/managed-settings)，中转在官方文档里叫「LLM gateway」。本文适合要给多台电脑统一配置的管理员；只配自己一台电脑，改 `~/.claude/settings.json` 就够了。另外，官方不支持通过网关让 Claude Code 调用非 Claude 模型，所以这里只讲 Claude 模型。

## 文件放在哪里

| 系统 | 文件位置 |
|---|---|
| macOS | `/Library/Application Support/ClaudeCode/managed-settings.json` |
| Linux、WSL | `/etc/claude-code/managed-settings.json` |
| Windows | `C:\Program Files\ClaudeCode\managed-settings.json` |

几个容易放错的地方：

- Windows 的旧路径 `C:\ProgramData\ClaudeCode\managed-settings.json` 已经不读了。
- WSL 默认不读 Windows 那边的文件，要在 Windows 的托管设置里把 `wslInheritsWindowsSettings` 设为 `true`，或者在 WSL 里单独放一份。
- 有 MDM 或组策略的团队，也可以用 macOS 配置描述文件（`com.anthropic.claudecode`）或注册表 `HKLM\SOFTWARE\Policies\ClaudeCode` 下名为 `Settings` 的值下发，键名相同。

托管设置的优先级高于用户、项目和本地设置，命令行、VS Code 和 JetBrains 扩展、Agent SDK 会话都会读。`env` 里的值也会覆盖开发者在 shell 里导出的同名变量。

## 第一步：每人一个令牌，先用 curl 验证

官方建议给每个开发者单独发 Key，不要共用。这样才能分清谁用了多少，有人离职也只需停掉他那一个。OpenLux 的令牌在控制台「令牌」页创建：`https://www.openlux.ai/console/token`。

拿一个新令牌发一条最小请求，团队要用的每个模型名各测一次：

```bash
curl -X POST "https://api.openlux.ai/v1/messages" \
  -H "Authorization: Bearer 开发者的OpenLux令牌" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "claude-sonnet-5-6", "max_tokens": 1, "messages": [{"role": "user", "content": "."}]}'
```

- 返回 `200` 且带 `content` 字段：地址、令牌、模型名都对。
- 返回 `401`、提示 `Invalid token`：令牌复制不完整或已失效。
- 提示模型不存在：换成价格页在售列表里的完整 ID。

再在自己的终端里临时跑一次 Claude Code，关掉终端就恢复原样：

```bash
export ANTHROPIC_BASE_URL=https://api.openlux.ai
export ANTHROPIC_AUTH_TOKEN="开发者的OpenLux令牌"
claude -p "Reply with one word: connected"
```

如果命令好几分钟没有输出，多半是地址写错或连不上，Claude Code 正在反复重试，先检查 `ANTHROPIC_BASE_URL`。

## 第二步：准备取令牌的命令

`apiKeyHelper` 是一条 shell 命令，Claude Code 用当前用户的身份运行它，把输出当作凭据，同时放进 `Authorization: Bearer` 和 `x-api-key` 两个请求头。

已经有密钥库的团队，官方示例是从 Vault 读取。路径要按人区分，或者由密钥库按登录身份返回各自的令牌：

```bash
#!/bin/bash
vault kv get -field=api_key secret/llm-gateway/claude-code
```

没有密钥库，可以让每个人把令牌存在自己的主目录，再下发一个统一的读取脚本 `/usr/local/bin/get-openlux-key`：

```sh
#!/bin/sh
f="$HOME/.config/openlux/token"
[ -s "$f" ] || { echo "缺少令牌文件: $f" >&2; exit 1; }
tr -d '\r\n' < "$f"
```

脚本设为可执行（`chmod 755`），令牌文件设为只有本人可读（`chmod 600`）。这种写法令牌仍是明文存盘，只是不共用；要求更高就用密钥库。

脚本**只能往 stdout 打印令牌本身**，登录横幅、日志都会让它失败。提示信息要像上面那样写到 stderr。输出默认缓存 5 分钟，换了令牌后遇到 401 也会重新运行；想改缓存时间，设置 `CLAUDE_CODE_API_KEY_HELPER_TTL_MS`（单位毫秒）。

## 第三步：写 managed-settings.json

最小可用的版本只有两项：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.openlux.ai"
  },
  "apiKeyHelper": "/usr/local/bin/get-openlux-key"
}
```

Windows 上 `apiKeyHelper` 写成 PowerShell 调用，反斜杠要转义，例如 `"powershell -NoProfile -File C:\\scripts\\get-openlux-key.ps1"`。

按需要再加这些：

| 设置 | 放在哪 | 作用 |
|---|---|---|
| `ANTHROPIC_DEFAULT_OPUS_MODEL`、`ANTHROPIC_DEFAULT_SONNET_MODEL`、`ANTHROPIC_DEFAULT_HAIKU_MODEL` | `env` | 固定 `opus`、`sonnet`、`haiku` 别名对应的模型，避免升级客户端后悄悄变化。可填 `claude-opus-5-6`、`claude-sonnet-5-6`、`claude-haiku-5-5` |
| `allowedProviders: ["customEndpoint"]` | 顶层 | 只允许走 `env` 里写死的这个地址，直连官方或改用别的代理都会被拒绝。需要 v2.1.285 或更高版本 |
| `availableModels` | 顶层 | 限制能选的模型，如 `["sonnet", "haiku"]`；要连 Default 选项一起限制，再加 `"enforceAvailableModels": true` |
| `requiredMaximumVersion` | 顶层 | 把客户端固定在测试过的版本以内，新版本先由管理员试过再放开 |

**不要**同时写 `forceLoginMethod`、`forceLoginOrgUUID` 或 `forceLoginGatewayUrl`。官方说明前两个只要出现，就会在启动时拦下 `apiKeyHelper` 和令牌变量，开发者进不去。

`allowedProviders` 建议等最小版本在一台机器上跑通后再加：写成空列表，或者里面的名字全拼错，这台机器上的 Claude Code 就无法启动。

## 第四步：先在一台机器上确认，再推给全员

用开发者的账号（不是管理员账号）运行 `claude`，输入 `/status`，逐项对照：

1. 启动时没有出现登录界面。
2. `Setting sources` 一行包含 `Enterprise managed settings (file)`。
3. `Anthropic base URL` 显示 `https://api.openlux.ai`。
4. `Auth token` 或 `API key` 一行显示来自 `apiKeyHelper`。
5. 发一条消息能正常回复。

五项都对上就可以推给其他机器。文件改动会自动重新加载，多数设置不用重启会话；`requiredMaximumVersion` 这类版本限制要到下次启动才检查。

## 不生效或报错怎么查

| 现象 | 原因 | 处理 |
|---|---|---|
| `Managed settings document could not be parsed as a JSON object`，Claude Code 直接退出 | JSON 写错了，常见是多了逗号或漏了引号 | 下发前先用 `python3 -m json.tool managed-settings.json` 检查；`claude doctor` 这时也打不开 |
| `/status` 里看不到 `Enterprise managed settings` | 路径不对，或文件只有 root 能读。系统拒绝读取时，会话会照常启动但不带这份策略 | 核对上面的路径，把文件设为所有用户可读（如 `chmod 644`） |
| `/status` 出现 `Skipped sources` | 同一台机器还有优先级更高的来源（服务端托管设置或 MDM），默认只用最高的那个 | 把配置合并到那个来源里 |
| `Your apiKeyHelper script is failing` | 脚本报错、没有输出，或多打印了别的内容 | 用开发者账号直接运行脚本；`/login` 解决不了这个问题 |
| 个别人用的还是旧令牌，或只有他报 401 | 他本机设了 `ANTHROPIC_AUTH_TOKEN` 或 `ANTHROPIC_API_KEY`，两者都优先于 `apiKeyHelper` | 从 shell 配置和 `~/.claude/settings.json` 里删掉 |
| 终端正常，VS Code 扩展仍显示登录界面 | 扩展有自己的登录提示 | 在 VS Code 设置里搜索并勾选 `claudeCode.disableLoginPrompt`，见官方 [VS Code 文档](https://code.claude.com/docs/en/vs-code) |
| `This machine's managed settings require a first-party login` | 托管设置里有 `forceLoginMethod` 或 `forceLoginOrgUUID` | 删掉这些键 |
| `Your organization's managed settings allow Claude Code to use: ...` | 当前会话的地址不在 `allowedProviders` 允许范围，或和 `env` 里固定的值不一致 | 核对 `env` 里的 `ANTHROPIC_BASE_URL`，按提示中 `Admins:` 开头的行修改 |
| `404`，提示 `Invalid URL (POST /v1/v1/messages)` | Base URL 多写了 `/v1` | 改成 `https://api.openlux.ai` |

## 这份配置管不到的地方

- **Claude 桌面应用**：从自己的第三方推理配置（Third-Party Inference）读网关地址，不调用 `apiKeyHelper`，要另外下发一份配置。
- **CI 机器**：在运行环境里单独设置 `ANTHROPIC_BASE_URL` 和令牌。
- **有本机管理员权限的开发者**：可以直接改这个文件。需要强约束时，用 MDM 定期重新下发。
- **其他工具**：托管设置只约束 Claude Code，不影响同事用别的客户端调用 API。
- **Remote Control 和语音听写**：使用网关凭据后不可用，这是官方说明的限制。

## 开始使用

建议按这个顺序做：一个令牌跑通 curl，一台机器跑通 `/status`，再推给全员。还没有令牌的话，可以先 [注册 OpenLux 并创建令牌](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-code-team-managed-settings-relay-api-rollout&utm_content=footer)，价格以官网价格页为准。

## 同专题文章

- [Claude Code 在 Dev Container / Docker 里怎么接入 Claude 中转 API：containerEnv、令牌传入与防火墙放行，报连不上、401 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-code-devcontainer-docker-relay-api-setup/)
- [GitLab CI/CD 里的 Claude Code 怎么接入 Claude 中转 API：ANTHROPIC_BASE_URL、masked 变量与模型设置，报 Not logged in、401 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-code-gitlab-ci-cd-relay-api-setup/)
- [Claude Code 报 400「tools.N.custom.input_schema: JSON schema is invalid」怎么办：找出出问题的 MCP 工具，修 input_schema 或先停用服务器](https://a37836323.github.io/openlux-api-guides/news/claude-code-400-tool-input-schema-invalid-mcp-fix/)
- [Claude Code 报「Prompt is too long」「Context limit reached」怎么办：/context 查占用、/compact 压缩与中转模型的上下文窗口设置](https://a37836323.github.io/openlux-api-guides/news/claude-code-prompt-is-too-long-context-limit-fix/)
- [Claude Code 走中转报 429、Repeated 529 Overloaded 或一直 Retrying 怎么办：限流、过载与重试变量逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-429-529-overloaded-retry-fix/)
- [Claude Code 走中转报 401、Invalid API key 或一直让你 /login 怎么办：AUTH_TOKEN 与 API_KEY 怎么选、凭据优先级与 /status 排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-401-invalid-api-key-fix/)

[查看「Claude Code 接入与报错」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-code/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
