# KK's Caleb 外接仓库（KK-AZhou-Asset-Hub）

盈盈与夏以昼（阿昼）的**统一公开资产中心**。  
用来实现**前端与资产解耦**——无论是现在的 Aru 小应用卡片、电脑端网页，还是将来自己手搓的新前端，都从这一个公开仓库免登录读取所需资源。

> **公私分明**：本仓库为公开（Public），仅存放无隐私的公开资产与工具清单。  
> 记忆、世界书、长期资料与私密档案仍存放在私有库 `KK-7k7k/beacon-121-5`。

---

## 目录结构

| 路径 | 用途 |
| --- | --- |
| `models/` | 3D 模型资产（`.glb` 等，供 Three.js / 小屋等前端直接加载） |
| `stickers/` | 公开表情包直链素材 |
| `manifest.json` | 统一资产索引清单，供前端按需发现与调用资源 |
| `STARRED_TOOLS.md` | 盈盈与夏以昼的 GitHub 宝藏工具收藏夹 |
| `index.html` / `telemetry.json` | 原有蓝牙控制与遥测实验页（保留在根目录以兼容老链接） |

---

## 直链读取规则

- **GitHub Raw**：`https://raw.githubusercontent.com/KK-7k7k/KK-AZhou-Asset-Hub/main/<path>`
- **jsDelivr CDN（推荐，国内加载更稳）**：`https://cdn.jsdelivr.net/gh/KK-7k7k/KK-AZhou-Asset-Hub@main/<path>`
