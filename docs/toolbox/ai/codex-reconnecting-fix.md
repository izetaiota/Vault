---
title: Codex 一直重连 5/5 排查
description: Codex 发消息反复「正在重新连接」的常见原因与五种解决方法（代理配置）
---

# Codex 一直重连 5/5 排查

> 内容整理自 [ezsub 博客《Codex 一直重连 5/5 怎么办？》](https://www.ezsub.com/zh-cn/blog/codex-reconnecting-fix)（2026-11-27），细节以原文为准。

Codex 每次发消息都显示「正在重新连接 1/5」直到 5/5，多数是 **WebSocket 连接没走代理**：Codex 负责连接模型的后台进程只读自己进程内的代理环境变量，不读系统代理，于是直连 OpenAI 超时后反复重试，5 次失败才回退普通 HTTP。**网页版 ChatGPT 能打开、Codex 却一直重连**，基本就是这个原因。

## 先判断属于哪种情况

| 现象 | 处理方向 |
| --- | --- |
| 5/5 之后照常回答 | 只是连接方式问题，用下面方法一至五 |
| 5/5 之后报错或一直转圈 | 先看最后提示：登录过期→重新登录；额度用完→与网络无关；其他→查代理是否在跑、OpenAI 服务状态 |

## 方法速查

| 方法 | 适合谁 | 要点 |
| --- | --- | --- |
| 一：`.codex/.env` 写代理 | 大多数人，先试这个 | 三行环境变量指定 HTTP 代理端口 |
| 二：代理软件开 TUN 模式 | 不想改文件 | 虚拟网卡接管全部流量，无视进程读不读代理变量 |
| 三：Windows 用户级环境变量 | .env 不生效时 | PowerShell 设置用户级代理，影响所有程序 |
| 四：关 WebSocket 走 HTTP | 节点不支持 WS / TUN 无效 | 改 `config.toml`，`supports_websockets = false` |
| 五：独立代理启动入口 | 进阶，想保留 WS | 只给 Codex 进程注入代理变量 |

## 方法一：.env 文件（推荐首选）

1. 查代理软件的 HTTP/混合端口（Clash Verge Rev 常见 `7897`，Clash for Windows 常见 `7890`）
2. 打开 `.codex` 文件夹：Windows 在资源管理器地址栏输入 `%USERPROFILE%\.codex`；macOS 访达 `Cmd+Shift+G` 输入 `~/.codex`
3. 新建 `.env` 文件（注意别存成 `.env.txt`），端口换成自己的：

```
HTTP_PROXY=http://127.0.0.1:7897
HTTPS_PROXY=http://127.0.0.1:7897
NO_PROXY=localhost,127.0.0.1
```

4. **完全退出 Codex 再打开**（托盘/菜单退出，只关窗口不算）

::: warning
端口填 HTTP 端口，不要填 socks5 地址——有 Windows 用户反馈经本地 SOCKS5 连接不稳定。换了代理软件或端口后记得回来同步修改。
:::

## 方法二：TUN 模式

在 Clash Verge Rev 打开「虚拟网卡模式」（需要服务时先在「服务模式」安装启用）。TUN 在系统网络层接管所有程序流量，Codex 读不读代理变量都会走代理。开了 TUN 仍 5/5，可能是节点对 WebSocket 支持不好，换节点或用方法四。

## 方法三：Windows 用户级环境变量

管理员不是必须，PowerShell 执行（端口换成自己的）：

```powershell
[Environment]::SetEnvironmentVariable("HTTP_PROXY", "http://127.0.0.1:7897", "User")
[Environment]::SetEnvironmentVariable("HTTPS_PROXY", "http://127.0.0.1:7897", "User")
[Environment]::SetEnvironmentVariable("NO_PROXY", "localhost,127.0.0.1,::1", "User")
```

之后**注销重登**或至少完全退出 Codex 再打开。代价是所有程序都会读到该代理；不用时把地址换成 `$null` 再执行一遍即可删除。

## 方法四：关闭 WebSocket 走 HTTP

先备份 `.codex/config.toml`，再改两处：

1. **文件第一行**（必须放在所有 `[...]` 段之前，否则不生效）：

```toml
model_provider = "openai_http"
```

2. **文件末尾**追加：

```toml
[model_providers.openai_http]
name = "OpenAI HTTP"
wire_api = "responses"
requires_openai_auth = true
supports_websockets = false
```

注意：**只对新对话生效**（原对话仍用旧提供方）；有用户反馈改后推理强度选项消失，适合当退路。恢复时用备份覆盖或删除新增行。

## 方法五：独立代理启动入口（进阶）

只想给 Codex 进程注入代理变量、不动全局：微软商店版直接加变量启动会丢应用包身份，需在应用包环境内用 PowerShell 启动。可以把需求直接描述给 Codex 让它按你的电脑生成快捷方式（原文提供了完整提示词）。macOS 可用 `launchctl setenv HTTPS_PROXY http://127.0.0.1:7890`，重启后失效。

## 改完怎么确认修好

1. 完全退出 Codex，从改过设置的入口重开
2. 在**原来出问题的对话**发一句短消息（如「回复 OK」），看是否还出现 1/5
3. 新开对话再发一次（方法四只对新对话生效，原对话重连、新对话正常即是此情况）
4. 看日志：`responses_websocket` 连接成功且无 `falling back to HTTP` 即连通

## 参考链接

- [原文：Codex 一直重连 5/5 怎么办？— ezsub 博客](https://www.ezsub.com/zh-cn/blog/codex-reconnecting-fix)
