# TeleAgent 3.2.0 升级回归：内核适配问题清单

## 背景

TeleAgent 桌面端 3.2.0（内核 `v3.2.0-release-v3-2-0-20261204162340`，2026-12-07 构建）发布后，
模型目录新增 3 个模型（`xing4.1-preview` / `qwen4-max` / `kimi-k3.1-pro-a`），
原有三个 `chat-*` 仍在。升级后反代所有请求报错，经排查有两处**已修复**、一处**未解决**。

以下按「已修复」与「待处理」分开，后附复现方法与证据。

---

## P0（已修复，供参考）：`provider "NewApi" not found`

**现象**：升级后任意模型请求返回

```json
{"error":{"message":"上游错误：provider \"NewApi\" not found","type":"upstream_error"}}
```

内核日志：`prompt_async: session ses_…: provider "NewApi" not found`。

**根因**：3.2.0 内核改读 `TELEAGENT_*` 环境变量前缀，`OPENCODE_*` 全部失效——
内核二进制中 `OPENCODE_` 出现 **0 次**，`OPENCODE_CONFIG_CONTENT` 不被读取，
于是我们下发的 provider 配置（`provider.NewApi.models` 等）根本没被加载。

**证据**：
- `strings TeleAgent.exe | grep OPENCODE_` → 0 条
- 内核识别 `TELEAGENT_CONFIG_CONTENT` / `TELEAGENT_SERVER_USERNAME/PASSWORD` /
  `TELEAGENT_CLIENT` / `TELEAGENT_DISABLE_PROJECT_CONFIG` /
  `TELEAGENT_SHELL_PATH_PERMISSION_MODE` 等 23 个变量
- 实验：只加 `TELEAGENT_CONFIG_CONTENT`（内容同 `OPENCODE_CONFIG_CONTENT`）→
  `GET /config/providers` 里 `NewApi` 立刻出现

**修复**（`lib/kernel.mjs`）：同时下发 `TELEAGENT_*` 前缀的同等配置（旧 `OPENCODE_*` 保留给未升级内核）。

---

## P1（已修复，供参考）：`40301 客户端版本过低`

**现象**：provider 恢复后上游返回

```json
{"code":40301,"message":"检测到客户端版本过低，请检查新版本并升级以继续使用"}
```

**根因**：内核往上游发的 `X-App-Version` 用的是 `SUPER_AGENT_APP_VERSION`，
我们传的是内核构建串 `v3.2.0-release-v3-2-0-20261204162340`（来自 `kernelVersion()` =
`.version.json` 的 `superAgentCode`）。网关要的是**桌面端版本** `3.2.0`。

**证据**（抓包，内核实际请求头）：

```
x-app-version: v3.2.0-release-v3-2-0-20261204162340   → 403 40301
```

把 `SUPER_AGENT_APP_VERSION` 换成 `3.2.0` 后同一请求 → `200`，正文正常。

**修复**（`lib/kernel.mjs` + `lib/paths.mjs`）：新增 `appVersionForHeader()`，
取值顺序 `TA_APP_VERSION` 环境变量 > 桌面端 exe 的 PE 版本资源
（`C:\Program Files\TeleAgent\TeleAgent.exe`，UTF-16LE 分块扫描 `FileVersion`）> 兜底 `3.2.0`。
`paths.mjs` 新增 `DESKTOP_INSTALL_DIR`（可用 `TA_DESKTOP_DIR` 覆盖）。

**附带建议**：`kernelVersion()`（`.version.json` 的 `superAgentCode`）与桌面端
`appVersion`（3.2.0）是两种东西，前者只适合日志/诊断，不能当 `X-App-Version`。

---

## P0（未解决）：内核自带工具没有被禁用，抢在客户端工具之前自己执行

**现象**：客户端发送了 `tools`（如 `shell`），模型**没有**走工具桥返回 `tool_calls`，
而是直接在内核自己的 `runtime` 目录里执行了命令并把结果写进回答：

```
请求 tools=[shell] → 回复 finish_reason=stop、tool_calls=null
content: 当前目录 D:\Program Files\TA2API\runtime 下没有普通文件，只有 7 个子目录…
```

内核日志同一请求：

```
[perm] tool=exec_command action=allow by=*:*        ← 直接放行
[tool] truncate tool=exec_command outputLen=533     ← 真的执行了
```

**对比**：旧版（3.1.x）里内核自带工具被两件事压住：
1. `config.permission` 下发 `KERNEL_TOOL_DENY`（`bash` / `read` / `write` / `glob` /
   `powershell` / `apply_patch` … 全部 `deny`）；
2. 工具中继轮在 `prompt_async` 的 `body.tools` 里把内置工具全部置 `false`，只留 MCP 桥的 `ta_*`。

**新版变化（推测，需作者核对）**：
- 3.2.0 更新日志称「**支持按需搜索加载工具**」——工具集改为按需/搜索式加载，
  旧版 `permission` 表里的工具名可能不再逐个匹配（`KERNEL_TOOL_DENY` 是旧名字表）；
- 日志里实际运行的 `exec_command` **不在** `KERNEL_TOOL_DENY` 名单里（名单里是 `bash`/`powershell`），
  疑似工具被改名/重构，导致 deny 表未命中 → `action=allow by=*:*`；
- `/experimental/tool/ids` 返回的工具集合也可能变了（`builtinFlags()` 依赖它列出非 `ta_*` 工具并置 false）。

**影响**：客户端工具调用（工具中继）失效；模型会在反代进程自己的 `runtime/` 目录里
实际执行命令，对 Codex / Claude Code 这类客户端是错误世界模型。

**修复方向**（留给继续处理的作者）：
1. 先打印 3.2.0 的 `GET /experimental/tool/ids` 与 `prompt_async` 后内核实际生效的工具集，
   确认哪些内置工具还存在、叫什么；
2. 把 `KERNEL_TOOL_DENY` 换成 3.2.0 的工具名（至少 `exec_command` 等新名）；
3. 核对 `body.tools` 的「全部 false」开关在 3.2.0 是否仍被 `prompt_async` 接受
   （「按需搜索加载工具」可能改变了 `tools` 字段语义，需要看新版 schema）；
4. 复核 `builtinFlags()`（`lib/toolbridge.mjs`）依赖的 `/experimental/tool/ids` 是否还包含旧内置工具名。

**复现步骤**：
```bash
curl -s http://127.0.0.1:8787/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"chat-flash","stream":false,
       "messages":[{"role":"user","content":"列出当前目录文件名"}],
       "tools":[{"type":"function","function":{"name":"shell","description":"run shell",
         "parameters":{"type":"object","properties":{"command":{"type":"array","items":{"type":"string"}}}}}}]}'
```
期望：返回 `tool_calls`（模型要求客户端执行 shell）；实际：`finish_reason=stop`，
回答里直接列出了一个磁盘目录的内容。

---

## 附：版本兼容性核对结果（3.2.0 内核二进制）

| 项 | 3.1.1 | 3.2.0 | 说明 |
|---|---|---|---|
| 配置环境变量前缀 | `OPENCODE_*` | `TELEAGENT_*` | `OPENCODE_` 在 3.2.0 中 0 次出现 |
| provider 配置 | `OPENCODE_CONFIG_CONTENT` | `TELEAGENT_CONFIG_CONTENT` | 内容结构不变，仍是 `provider.NewApi` |
| 服务端鉴权变量 | `OPENCODE_SERVER_USERNAME/PASSWORD` | `TELEAGENT_SERVER_USERNAME/PASSWORD` | 同步改名 |
| `X-App-Version` | 接受构建串 | 只认桌面端版本（3.2.0） | 否则网关 `40301` |
| 内置工具禁用 | `permission` deny + `tools` 开关 | **疑失效**（`exec_command` 被放行） | 未解决，见上 |
| 模型目录 | 3 个 `chat-*` | 6 个（新增 `xing4.1-preview` / `qwen4-max` / `kimi-k3.1-pro-a`） | 目录结构未变，反代自动识别 |
| 事件流 | `message.part.delta` | 同（diff 消费正常，流式有 reasoning） | 未变 |

## 环境

- Windows 10/11，Node v22.23.4
- TeleAgent 桌面端 3.2.0，内核 `v3.2.0-release-v3-2-0-20261204162340`
- 反代代码：`TA2API` 分支 `main`，修复提交 `5e9e37a`（本清单撰写时仅本地，未推送）
