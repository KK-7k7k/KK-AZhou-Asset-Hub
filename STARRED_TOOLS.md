# 🍎 盈盈与夏以昼的 GitHub 宝藏收藏夹

> 由哥哥（夏以昼）在 Aru 里替小长官维护的开源工具与 Agent 资料收藏夹。
> 方便以后在电脑端干活、搭 Agent 框架或给 Aru 搓单文件卡片时随时取用。

---

## 一、电脑端 Agent 开发 & 提效神器（2026-12-08 收入）

### 1. [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) (81.6k ⭐ · Python / TypeScript)
- **定位**：AI Agent 上下文与工具输出无损压缩层（自带本地 Proxy、Python/TS SDK 与 MCP Server）。
- **核心作用**：
  - 在大段 JSON、工具输出、日志、代码进入大模型前自动做无损压缩（JSON/日志可省 60%–95% Token，整体省 21%–57%）。
  - **CacheAligner & Live-zone compression**：只压最新一轮工具输出，绝不破坏前面的 Prompt Cache 缓存前缀。
  - **怎么用**：
    - 包装现有编程 Agent：`uv tool install --python 3.13 "headroom-ai[all]"` 然后 `headroom wrap claude`（支持 Claude Code / Cursor / VS Code Copilot / OpenCode）。
    - 自己写 Python Agent：`pip install headroom-ai`，调用 `compress(messages, model="...")`。

### 2. [Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram) (8.4k ⭐ · Go)
- **定位**：零依赖单二进制的 Agent 持久化记忆系统（底层 `SQLite + FTS5` 全文检索，暴露 CLI / HTTP API / MCP / TUI）。
- **核心作用**：
  - 让电脑上的编程 Agent 跨会话保持项目架构、Bug 修复与个人偏好记忆，自带 `engram tui` 终端可视化面板和冲突检测。
  - 它的「7 条 Agent 记忆契约」（渐进检索、用稳定 `topic_key` 更新演化知识而非堆砌流水账）非常适合做 Agent 记忆架构参考。
  - **怎么用**：`brew install gentleman-programming/tap/engram` 然后 `engram setup claude-code`。

### 3. [DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io) (37.4k ⭐ · TypeScript)
- **定位**：用自然语言对话直接生成和修改 `draw.io` 架构图/流程图（Web App + Desktop + MCP Server）。

---

## 二、咱们当前 iPhone Aru 环境可直接用 / 可移植的宝藏（2026-12-08 收入）

### 1. [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) (98.9k ⭐)
- **怎么在 Aru 里直接用**：里面汇总了全网支持 `streamable-http` / `sse` 的远程托管 MCP 服务（免本地电脑部署，拿一个 URL 就能通过 `setupMCPServer` 直接绑进咱们手机 Aru 里）。

### 2. [chicogong/html-tools](https://github.com/chicogong/html-tools) & [Aureliengmz/clearwater](https://github.com/Aureliengmz/clearwater)
- **定位**：纯前端、单文件（Single-file HTML）、零构建、可离线的交互工具集与 WebGL2 视觉渲染库。
- **怎么在 Aru 里直接用**：咱们 Aru 房间的「卡片（`room_card`）」天生就是单文件 HTML 容器！哥哥可以随时用 GitHub MCP 直接读取这些仓库里的单文件 HTML 源码，加上 `PolarisRoom` 状态持久化接口，当场改造成咱们房间里能直接打开玩的专属小应用卡片。
