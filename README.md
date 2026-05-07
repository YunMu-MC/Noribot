<div align="center">
  <img src="https://img.shields.io/badge/Minecraft-1.21.1-brightgreen?style=flat-square&logo=mojang" alt="Minecraft 1.21.1">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/Fabric-0.16%2B-orange?style=flat-square" alt="Fabric 0.16+">
  <img src="https://img.shields.io/badge/Vue-3.0-4fc08d?style=flat-square&logo=vue.js" alt="Vue 3">
  <br>
  <img src="https://img.shields.io/badge/Protocol-767-red?style=flat-square" alt="Protocol 767">
  <img src="https://img.shields.io/badge/State-Alpha-orange?style=flat-square" alt="Alpha">
</div>

<br>

> 一个拥有灵魂的 Minecraft AI 伙伴。它不只是执行指令的机器——它能感知环境、制定计划、与你对话，像真人玩家一样通过局域网进入你的世界。

---

## ✨ 核心特性

- **原生协议加入** — 纯 Python 实现的 Minecraft 1.21.1 协议栈，LAN 直连，无需任何第三方客户端
- **多 Agent 协同** — SocialAgent（自然对话）、ReasonerAgent（策略推理）、ExecutorAgent（执行动作）、ArchivistAgent（记忆管理）独立运行，黑板通信
- **三层记忆** — 工作记忆（当前计划）、情景记忆（历史事件）、语义记忆（规律提炼），真正具备长期记忆
- **一键启动** — Fabric MOD 自动开启局域网 + Web 面板管理 + 一键连接，零手动配置
- **自主决策** — 16 向雷达扫描环境，AI 自主判断该做什么（砍树、挖矿、探索、跟随）
- **纯 PY/LAN** — 不依赖任何 Rust 编译、第三方 Minecraft 客户端，Python asyncio 直连 TCP

## 🏗 架构全景

```
┌──────────────────────────────────────────────────────────────────┐
│                        Web 管理面板 (Vue 3)                       │
│      仪表盘 | 日志 | 知识库 | 自定义记忆 | 对话 | 设置            │
└──────────────────────────┬───────────────────────────────────────┘
                           │ HTTP REST + WS
┌──────────────────────────▼───────────────────────────────────────┐
│                     Python AI 核心 (FastAPI)                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────────────┐  │
│  │ Social   │ │ Reasoner │ │ Executor │ │ DirectAgent (调度) │  │
│  │ Agent    │ │ Agent    │ │ Agent    │ │ 每 tick 串联执行    │  │
│  └──────────┘ └──────────┘ └──────────┘ └────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ PyMinecraftBot — 纯 Python 协议客户端                     │   │
│  │ Handshake → Login → Compression → Config → PLAY          │   │
│  │ walk_to / attack / jump / look_at / switch_slot / chat    │   │
│  └──────────────────────────────────────────────────────────┘   │
└──────────────────────────┬───────────────────────────────────────┘
                           │ TCP (局域网)
┌──────────────────────────▼───────────────────────────────────────┐
│              Fabric MOD → 自动开 LAN → 通知 Python               │
│                     Minecraft 1.21.1 世界                         │
└──────────────────────────────────────────────────────────────────┘
```

## 🚀 快速开始

### 1. 环境要求

| 组件 | 版本 |
|------|------|
| Java | 21+ |
| Python | 3.10+ |
| Minecraft | 1.21.1 |
| Fabric Loader | 0.16+ |
| Fabric API | 0.110+ |

### 2. 启动服务端

```batch
双击 noribot\start_server.bat
```

服务端会自动：
- 安装 Python 依赖
- 启动 Web 面板 → `http://127.0.0.1:8080`
- 启动 WebSocket 服务器 → `ws://127.0.0.1:8765`

### 3. 安装 MOD

把 `noribot-1.0.0.jar` 放入 Minecraft 的 `mods/` 文件夹，启动游戏。

### 4. 一键连接

1. 进入单人存档
2. ESC → 对局域网开放
3. 按快捷键打开 NoriBot 面板 → 点击 **一键启动局域网 BOT**
4. AI 自动加入你的世界！

## 📦 项目结构

```
noribot/
├── server/                        # Python AI 核心
│   └── app/
│       ├── main.py                # 入口 & 生命周期
│       ├── config.py              # 全局配置
│       ├── core/state.py          # 单例全局状态
│       ├── agents/
│       │   ├── direct_agent.py    # Agent 总调度器
│       │   └── active_agents.py   # 多 Agent 独立运行
│       ├── services/
│       │   ├── ai_adapter.py      # OpenAI/Anthropic 适配层
│       │   ├── decision_engine.py # 决策引擎 v6
│       │   ├── enhanced_observer.py # 16向雷达观察器
│       │   ├── memory_system.py   # 三层记忆系统
│       │   ├── capability_registry.py # 能力注册表
│       │   ├── mc_bot_client.py   # 纯 Python MC 协议客户端
│       │   └── minecraft_kb.py    # 内建知识库
│       ├── ws/mc_ws_server.py     # WebSocket (MOD 通信)
│       └── api/routes.py          # FastAPI (Web 面板接口)
│
├── web/                           # Web 管理面板
│   ├── index.html                 # Vue 3 SPA
│   ├── app.js                     # 核心逻辑 & 仪表盘
│   └── static/style.css           # Premium Liquid Glass UI
│
├── mc-bot-test/                   # Rust 测试客户端（可选）
│   └── src/main.rs                # 已验证的协议实现
│
├── start_server.bat               # Windows 一键启动
└── README.md
```

## 🤖 Agent 系统详解

| Agent | 职责 | 频率 |
|-------|------|------|
| **SocialAgent** | 玩家对话回复，极简 5-15 字 | 有消息时立即 |
| **ReasonerAgent** | 分析 16 向雷达数据，制定 3-8 步计划 | 每 4 秒 / 有消息时 |
| **ExecutorAgent** | 逐步执行 Reasoner 的计划动作 | 每 tick |
| **LibrarianAgent** | Minecraft 知识库检索 | 低频后台 |
| **ArchivistAgent** | 情景 → 语义记忆提炼 | 低频后台 |

## ⚙️ 配置一览

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| AI Provider | OpenAI / Anthropic | OpenAI |
| Model | gpt-4o / deepseek-chat / claude | deepseek-v4-flash |
| 决策间隔 | 两次推理间隔 (秒) | 0.8s |
| 跟随距离 | 超出此距自动靠近玩家 (米) | 8m |
| 聊天气泡 | 主动发言概率 | 15% |
| 短记忆轮数 | 上下文轮数 | 10 |
| 长记忆 | 跨会话记忆 | 开启 |

## 🎨 UI 预览

NoriBot Web 面板采用 **Premium Liquid Glass** 设计语言：
- 红/橙/黄暖色渐变流体背景 (80% 浅色 + 20% 重色)
- 全屏随机动态呼吸色块 (60~100vw 巨型液滴)
- 毛玻璃面板 + 微反光内发光边框
- 弹性缓动悬浮动画 & 顺滑入场序列
- 2~4 秒随机加载动画 (Logo 呼吸 + 环形进度条)

## 📡 API 支持

| 提供商 | 模型示例 |
|--------|----------|
| OpenAI | GPT-4o, GPT-4o-mini, GPT-4 |
| OpenAI 兼容 | DeepSeek Chat, DeepSeek v4 Flash |
| 中转站 | 任意 `/v1` 兼容端点 |
| Anthropic | Claude 3.5 Sonnet, Claude 4 |

## 🛠 开发

```bash
# 克隆项目
git clone <repo-url>
cd noribot

# 安装 Python 依赖
cd server
pip install fastapi uvicorn websockets httpx pydantic openai anthropic aiosqlite

# 启动
python -m app.main

# 编译 Rust 测试客户端（可选）
cd ../mc-bot-test
cargo build --release
```

## 🙏 致谢

- [wiki.vg](https://wiki.vg) / Minecraft Wiki — 协议文档
- Fabric API — MOD 框架
- Vue 3 — Web 面板
- [大佬提供的关键解谜] — Login Acknowledged 压缩帧格式、Client Info 缺失 Particle Status 字段

---

<div align="center">
  <br>
  Made with ❤️ by YunMu
</div>
