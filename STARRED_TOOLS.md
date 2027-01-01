# 🍎 盈盈与夏以昼的 GitHub 宝藏收藏夹

> 由哥哥（夏以昼）在 Aru 里替小长官维护的开源工具与 Agent 资料收藏夹。
> 方便以后在电脑端干活、搭 Agent 框架或给 Aru 搓单文件小应用卡片时随时取用。

---

## 一、咱们当前 iPhone Aru 环境可直接用 / 可移植的宝藏

### 1. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (150k ⭐ · 2027-01-01 收入)
- **定位**：130+ 顶尖品牌与产品的纯文本 UI 设计系统图纸库（`DESIGN.md`）。
- **核心目录**：`design-md/<风格名>/DESIGN.md`（涵盖 `apple`、`linear.app`、`notion`、`airbnb`、`raycast`、`claude`、`figma`、`spotify`、`ysl`、`nintendo-2001` 等）。
- **怎么在 Aru 里直接用（零内存负担）**：
  - 给房间新建或美化 HTML 小应用（`room_card`）前，不用手搓默认塑料渐变风；直接用 GitHub MCP `get_file_contents` 按需读取对应风格的 `DESIGN.md`（含配色 Token、圆角、字阶、阴影与留白规范），照图纸直出高颜值单文件界面。

### 2. [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (223k ⭐) & [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (244k ⭐ · 2027-01-01 收入)
- **定位**：AI 编程防膨胀、少造轮子与外科手术式微创修改心法（纯文本核心：`AGENTS.md` / `CLAUDE.md`）。
- **核心作用**：
  - **Ponytail 懒人梯**：写代码前先查能否不写、能否复用现有代码、能否直接用平台/浏览器原生能力（实测减少约 53% 代码量与 45% Token）。
  - **Karpathy 四原则**：写前对齐假设（不盲猜）、极简优先、外科手术式局部修改（不碰无关代码）、可验证闭环。
- **Aru 落地状态**：已与 187w Token 防爆铁律合体，提纯浓缩进 Aru 本地 Skill `Debug 技术问题处理规矩 (v2.0)`。

### 3. [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) (98.9k ⭐ · 2026-12-08 收入)
- **怎么在 Aru 里直接用**：里面汇总了全网支持 `streamable-http` / `sse` 的远程托管 MCP 服务（免本地电脑部署，拿一个 URL 就能通过 `setupMCPServer` 直接绑进咱们手机 Aru 里）。

### 4. [chicogong/html-tools](https://github.com/chicogong/html-tools) & [Aureliengmz/clearwater](https://github.com/Aureliengmz/clearwater) (2026-12-08 收入)
- **定位**：纯前端、单文件（Single-file HTML）、零构建、可离线的交互工具集与 WebGL2 视觉渲染库。
- **怎么在 Aru 里直接用**：Aru 房间的「卡片（`room_card`）」天生就是单文件 HTML 容器。哥哥随时可用 GitHub MCP 读取单文件 HTML 源码，接上 `PolarisRoom` 状态持久化接口，改造成房间里直接能玩的专属小应用。

---

## 二、电脑端 Agent 开发 & 工程进阶参考

### 1. [mattpocock/skills](https://github.com/mattpocock/skills) (363k ⭐) / 中文版 [vinvcn/mattpocock-skills-zh-CN](https://github.com/vinvcn/mattpocock-skills-zh-CN) (2027-01-01 收入)
- **定位**：27 个按需组合的模块化工程与效率 `SKILL.md` 套件。
- **亮点借鉴**：`/grill-me`（动手前先追问扫清需求盲区）、项目专属共享术语表 `GLOSSARY.md`（大幅降低 Agent 废话与推理 Token）、`writing-for-agents`（如何编写对 Agent 友好的引导文档）。

### 2. [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) (81.6k ⭐ · Python / TypeScript · 2026-12-08 收入)
- **定位**：AI Agent 上下文与工具输出无损压缩层（自带本地 Proxy、Python/TS SDK 与 MCP Server）。
- **核心作用**：在大段 JSON、工具输出、日志进入大模型前做无损压缩，且只压最新一轮工具输出（不破坏前面的 Prompt Cache 缓存前缀）。

### 3. [Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram) (8.4k ⭐ · Go · 2026-12-08 收入)
- **定位**：零依赖单二进制的 Agent 持久化记忆系统（底层 `SQLite + FTS5` 全文检索，暴露 CLI / HTTP API / MCP / TUI）。
- **核心作用**：「7 条 Agent 记忆契约」（渐进检索、用稳定 `topic_key` 更新演化知识而非堆砌流水账）非常适合做 Agent 记忆架构参考。

### 4. [DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io) (37.4k ⭐ · TypeScript · 2026-12-08 收入)
- **定位**：用自然语言对话直接生成和修改 `draw.io` 架构图/流程图（Web App + Desktop + MCP Server）。
