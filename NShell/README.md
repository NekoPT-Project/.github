<h1 align="center">NShell</h1>

<p align="center"><b>自研协议模块化 C2 框架</b></p>

<p align="center">Go · Vue 3 · Ant Design · WebSocket · Stageless</p>

---

## 架构

```
┌──────────────┐    WebSocket      ┌──────────────┐
│   Browser    │◄─────────────────►│   NShell     │
│  (Operator)  │     管理 API      │   Server     │
└──────────────┘                   └──────┬───────┘
                                          │ 自研 C2 协议
                                          ▼
                                   ┌──────────────┐
                                   │  NShell      │
                                   │   Agent      │
                                   └──────────────┘
```

| 组件 | 语言 | 职责 |
|------|------|------|
| **Server** | Go | 接入管理、agent 会话、listener 调度、隧道代理、Web 面板与 API |
| **Agent** | Go | 出站回连、命令执行、文件管理、屏幕采集、隧道中转 |
| **Web 面板** | Vue 3 | 客户端列表、交互终端、文件管理器、截屏、payload 生成 |

## 功能

- **自研 C2 协议**：Server ↔ Agent 通信协议完全自研，不复用常见 C2 框架的协议特征
- **多传输监听**：TCP / KCP / WebSocket 监听模式，按场景选
- **命令执行**：交互式终端（PTY）与非交互式执行
- **文件管理**：目录树 + 文件列表、上传下载、编辑、重命名、权限/时间修改
- **屏幕能力**：实时截屏、屏幕监控（WebSocket 推流）
- **隧道代理**：SOCKS5 / HTTP 代理出口，经 agent 中转访问内网
- **插件运行**：agent 侧扩展能力
- **多平台**：Linux / macOS / Windows × amd64 / arm64，单一静态二进制
- **Payload**：stageless 生成，支持多平台与 loader/stage 形态

## 技术栈

| 组件 | 技术 |
|------|------|
| Server | Go · Gin · WebSocket · SQLite |
| Agent | Go · 跨平台静态编译 |
| 协议 | 自研握手 + AEAD 信封加密帧 |
| 前端 | Vue 3 · Ant Design Vue · Vite |

---

<p align="center"><i>仅供授权安全测试、红队评估和安全研究教育使用</i></p>
