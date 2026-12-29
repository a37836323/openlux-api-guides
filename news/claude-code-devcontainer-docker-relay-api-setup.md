---
layout: default
title: "Claude Code 在 Dev Container / Docker 里怎么接入 Claude 中转 API：containerEnv、令牌传入与防火墙放行，报连不上、401 怎么办"
description: "在 Dev Container、Codespaces 或 Docker 里让 Claude Code 走 Claude 中转 API：用 containerEnv 传 ANTHROPIC_BASE_URL 和令牌，给官方参考容器的防火墙放行中转域名，并排查连不上、反复登录、401 和 404。"
permalink: /news/claude-code-devcontainer-docker-relay-api-setup/
date: 2026-12-30
---

> 更新日期：2026-12-30 · 一手来源：[Claude Code 官方文档](https://code.claude.com/docs/en/devcontainer)

# Claude Code 在 Dev Container / Docker 里怎么接入 Claude 中转 API：containerEnv、令牌传入与防火墙放行，报连不上、401 怎么办

先说结论：容器不会自动继承你电脑上的环境变量，要在 `.devcontainer/devcontainer.json` 的 `containerEnv` 里把 `ANTHROPIC_BASE_URL` 和 `ANTHROPIC_AUTH_TOKEN` 传进去，再重建容器。接 OpenLux 时，Base URL 填 `https://api.openlux.ai`，**不带 `/v1`**，Claude Code 会自己拼 `/v1/messages`。

如果你用的是 Anthropic 官方仓库里那套带防火墙的参考容器，还要多做一步：它的脚本只放行名单内的域名，中转域名不在里面，不加就会一直连不上。

步骤依据是 Claude Code 官方文档 [Development containers](https://code.claude.com/docs/en/devcontainer) 和 [Connect Claude Code to an LLM gateway](https://code.claude.com/docs/en/llm-gateway-connect)，中转在官方文档里叫「LLM gateway」。本文适合 VS Code Dev Containers、GitHub Codespaces 和直接 `docker run` 的用户。官方不支持通过网关让 Claude Code 调用非 Claude 模型，所以这里只讲 Claude 模型。

## 先选一种传变量的方式

| 场景 | 写在哪里 | 改完要做什么 |
|---|---|---|
| Dockerfile 或镜像方式的 Dev Container | `containerEnv` | 重建容器 |
| 令牌经常更换 | 令牌写 `remoteEnv`，地址仍写 `containerEnv` | 不用完整重建，重新连接容器 |
| Docker Compose 方式的 Dev Container | 地址写 `docker-compose.yml` 的 `environment`，令牌写 `remoteEnv` | 改 Compose 文件后重建容器 |
| GitHub Codespaces | Codespaces secret | 新建 codespace，或停止后再启动 |
| 不用编辑器，直接跑容器 | `docker run -e` | 重新运行容器 |

`containerEnv` 设在容器本身上，里面所有进程都能读到，但值在容器存在期间不会变。`remoteEnv` 只对编辑器和它打开的终端等子进程生效。两者的区别见 [Dev Container 规范](https://github.com/devcontainers/spec/blob/main/docs/specs/devcontainerjson-reference.md)。

## 第一步：在自己电脑上导出令牌

令牌在 OpenLux 控制台「令牌」页创建：`https://www.openlux.ai/console/token`。建议给容器单独建一个，出问题时只删这一个。

在 macOS 或 Linux 上，把下面这行加进 shell 的启动文件（macOS 默认的 zsh 可以用 `~/.zshenv`）：

```bash
export ANTHROPIC_AUTH_TOKEN=你的OpenLux令牌
```

Windows 上在系统设置里新建同名的用户环境变量。然后**完全退出并重新打开 VS Code**，它才能读到新变量。

不要把令牌直接写进 `devcontainer.json`。这个文件会提交到仓库，所有克隆的人都看得到。

## 第二步：写 devcontainer.json

下面是一份最小配置，用官方的 Dev Container Feature 安装 Claude Code：

```json
{
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
  "features": {
    "ghcr.io/anthropics/devcontainer-features/claude-code:1.0": {}
  },
  "containerEnv": {
    "ANTHROPIC_BASE_URL": "https://api.openlux.ai",
    "ANTHROPIC_AUTH_TOKEN": "${localEnv:ANTHROPIC_AUTH_TOKEN}"
  }
}
```

- `${localEnv:...}` 会读取你电脑上的同名变量。电脑上没设时，它得到的是空值，不会报错，所以后面要检查一次。
- 已经有 `containerEnv` 的项目，把这两行加进原来的对象里，不要再写第二个 `containerEnv`。
- 想固定默认模型，可以再加一行 `"ANTHROPIC_MODEL": "claude-sonnet-5-6"`。模型 ID 以 OpenLux 价格页的在售列表为准。

保存后打开命令面板，运行 **Dev Containers: Rebuild Container**。只重新加载窗口，`containerEnv` 的新值不会生效。

## 第三步：在容器里验证

在容器内的终端先看变量有没有传进来，第二行只显示有没有，不会打印令牌：

```bash
echo "$ANTHROPIC_BASE_URL"
[ -n "$ANTHROPIC_AUTH_TOKEN" ] && echo "令牌已传入" || echo "令牌为空"
```

再发一条最小请求：

```bash
curl -sS -w '\n%{http_code}\n' -X POST "$ANTHROPIC_BASE_URL/v1/messages" \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "claude-sonnet-5-6", "max_tokens": 1, "messages": [{"role": "user", "content": "."}]}'
```

返回以 `{"id":"msg_` 开头、带 `content` 字段的 JSON，说明容器网络、地址和令牌都正常。

最后运行 `claude`，发一条消息，再输入 `/status`。`Anthropic base URL` 一行显示 `https://api.openlux.ai`，`Auth token` 一行写着 `ANTHROPIC_AUTH_TOKEN`，就是接好了。

## 用了官方参考容器：把中转域名加进防火墙

官方仓库的参考容器带一个 [init-firewall.sh](https://github.com/anthropics/claude-code/blob/main/.devcontainer/init-firewall.sh)，每次启动容器时运行，除了 DNS、SSH 和宿主机所在网段，只放行 GitHub 的地址段和脚本里列出的几个域名。名单里有 `api.anthropic.com`，没有任何中转地址。

打开 `.devcontainer/init-firewall.sh`，找到 `for domain in` 这一段，加上中转域名：

```bash
for domain in \
    "api.openlux.ai" \
    "registry.npmjs.org" \
    "api.anthropic.com" \
```

后面原有的几行保持不动。这里只写域名，不带 `https://`，也不带路径。改完要**重建容器**，因为脚本是构建镜像时复制进去的。

还有一点容易忽略：脚本在启动时把域名解析成 IP 再放行，之后不会自动更新。如果用了一段时间突然连不上，而电脑上访问正常，可能是域名换了 IP，把容器停掉再启动，让脚本重新解析一次。

自己写的防火墙或公司代理也一样，要放行 `api.openlux.ai` 的 443 端口。Claude Code 还有一些不经过中转的后台请求，例如遥测和更新检查，不需要的话在 `containerEnv` 里加 `"CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"`，同时自动更新也会停掉。

## Codespaces 和 docker run 的写法

**GitHub Codespaces**：在 GitHub 个人设置里添加名为 `ANTHROPIC_AUTH_TOKEN` 的 Codespaces secret，并授权给对应仓库，它会自动变成容器里的环境变量。`devcontainer.json` 只留 `ANTHROPIC_BASE_URL`，删掉 `${localEnv:...}` 那一行，因为在云端它读的是云主机的变量，不是你的电脑。

**直接用 Docker**：先准备一个装了 Claude Code 的镜像。npm 安装要求 Node.js 18 或更高：

```dockerfile
FROM node:20
RUN npm install -g @anthropic-ai/claude-code
USER node
WORKDIR /workspace
```

构建后运行。`-e` 后面只写变量名时，Docker 会取你当前终端里导出的同名变量，令牌就不会留在命令历史里：

```bash
docker build -t claude-code-box .
docker run -it --rm \
  -e ANTHROPIC_BASE_URL=https://api.openlux.ai \
  -e ANTHROPIC_AUTH_TOKEN \
  -v "$PWD":/workspace \
  claude-code-box claude
```

## 重建后又要重新设置怎么办

容器的主目录在重建时会清空，令牌靠环境变量传入不受影响，但主题、信任目录、会话记录会丢。官方做法是挂一个命名卷，并把 `CLAUDE_CONFIG_DIR` 指到同一路径。以用户名 `node` 为例，在 `devcontainer.json` 里加：

```json
"mounts": [
  "source=claude-code-config,target=/home/node/.claude,type=volume"
],
"containerEnv": {
  "CLAUDE_CONFIG_DIR": "/home/node/.claude"
}
```

`/home/node` 要换成你容器里 `remoteUser` 的主目录，`containerEnv` 同样要和前面的合并成一个。

## 常见报错对照

| 现象 | 多半是什么原因 | 处理 |
|---|---|---|
| `Unable to connect to Anthropic services`，提到 `api.anthropic.com` 或 `platform.claude.com` | 令牌没传进容器，Claude Code 走到了官方登录前的连通检查 | 按第三步检查变量，补上后重建容器 |
| 一直要求登录 | 令牌为空，或只写在项目的 `.claude/settings.json` 里，要过了首次向导才生效 | 改用 `containerEnv`，或写进容器内的 `~/.claude/settings.json` |
| `Connection refused`、`EHOSTUNREACH`，电脑上 curl 正常、容器里 curl 失败 | 容器防火墙没放行中转域名 | 加进 `init-firewall.sh` 并重建 |
| `ENOTFOUND` | 域名写错，或容器的 DNS 解析不了 | 核对地址，在容器里单独测 curl |
| `401`，提示 `Invalid token` | 令牌复制不完整、已删除，或还是旧值 | 换新令牌后退出 VS Code 重开，再重建容器 |
| `404`，提示 `Invalid URL (POST /v1/v1/messages)` | Base URL 多写了 `/v1` | 改成 `https://api.openlux.ai` |
| 地址填的是 `localhost` 上的本地代理，容器里连不上 | 容器里的 `localhost` 指容器自己 | 直接填中转的公网地址 |
| 终端里正常，VS Code 面板仍要求登录 | 扩展有自己的登录界面 | 在 VS Code 设置里勾选 `claudeCode.disableLoginPrompt`，并把两个变量写进容器内 `~/.claude/settings.json` 的 `env` |

第一行的判断除了官方说明，我们还在 Claude Code 2.1.354 上模拟断网对比过：没有令牌时停在这条报错，设了 `ANTHROPIC_AUTH_TOKEN` 则直接跳过。这次对比是在普通终端里做的，没有用真实令牌在容器里跑完整流程，请以第三步的验证结果为准。

更细的排查可以看 [Claude Code 报 401 的排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-401-invalid-api-key-fix/) 和 [连接失败与超时的排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-unable-to-connect-timeout-fix/)。

## 安全提醒

容器能隔离命令，但隔离不了已经传进去的令牌：容器里运行的任何代码都能读到环境变量。官方也提醒，用 `--dangerously-skip-permissions` 时，恶意项目可以带走容器里能访问到的内容，所以只对信任的仓库这样用，也不要把 `~/.ssh` 之类的目录挂进去。这个参数不能以 root 身份使用，`remoteUser` 要设成普通用户。

还没有令牌的话，可以先 [注册 OpenLux 并创建令牌](https://api.openlux.ai/register?channel=c_tiu9nw5h&utm_source=openlux_api_guides&utm_medium=owned_content&utm_campaign=claude-code-devcontainer-docker-relay-api-setup&utm_content=footer)，再按上面三步配置。

## 同专题文章

- [Claude Code 团队怎么统一接入 Claude 中转 API：managed-settings.json 下发 Base URL、每人一个 Key，不生效怎么查](https://a37836323.github.io/openlux-api-guides/news/claude-code-team-managed-settings-relay-api-rollout/)
- [GitLab CI/CD 里的 Claude Code 怎么接入 Claude 中转 API：ANTHROPIC_BASE_URL、masked 变量与模型设置，报 Not logged in、401 怎么办](https://a37836323.github.io/openlux-api-guides/news/claude-code-gitlab-ci-cd-relay-api-setup/)
- [Claude Code 报 400「tools.N.custom.input_schema: JSON schema is invalid」怎么办：找出出问题的 MCP 工具，修 input_schema 或先停用服务器](https://a37836323.github.io/openlux-api-guides/news/claude-code-400-tool-input-schema-invalid-mcp-fix/)
- [Claude Code 报「Prompt is too long」「Context limit reached」怎么办：/context 查占用、/compact 压缩与中转模型的上下文窗口设置](https://a37836323.github.io/openlux-api-guides/news/claude-code-prompt-is-too-long-context-limit-fix/)
- [Claude Code 走中转报 429、Repeated 529 Overloaded 或一直 Retrying 怎么办：限流、过载与重试变量逐项排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-429-529-overloaded-retry-fix/)
- [Claude Code 走中转报 401、Invalid API key 或一直让你 /login 怎么办：AUTH_TOKEN 与 API_KEY 怎么选、凭据优先级与 /status 排查](https://a37836323.github.io/openlux-api-guides/news/claude-code-relay-401-invalid-api-key-fix/)

[查看「Claude Code 接入与报错」全部文章](https://a37836323.github.io/openlux-api-guides/topics/claude-code/) · [全部文章目录](https://a37836323.github.io/openlux-api-guides/news/)
