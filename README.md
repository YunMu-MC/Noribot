# MC AI Bot

Minecraft 联机 AI Bot —— AI 以玩家身份进入你的世界，能自主决策、聊天互动、听从指令。

## 项目结构

```
noribot/
├── mod/                    # Minecraft Fabric MOD (Java)
│   ├── build.gradle
│   └── src/main/java/com/mcaibot/
│       ├── MCAIBotMod.java          # 主类
│       ├── BotConfig.java           # 配置
│       ├── network/
│       │   └── WebSocketClient.java # WebSocket 客户端
│       ├── world/
│       │   └── WorldStateProvider.java # 世界状态采集
│       ├── action/
│       │   └── ActionExecutor.java     # 动作执行器
│       ├── chat/
│       │   └── ChatHandler.java        # 聊天处理
│       └── mixin/
│           ├── ChatMixin.java                # 聊天拦截
│           ├── GameRendererMixin.java        # 键位注入
│           └── ClientPlayNetworkHandlerMixin.java # 加入世界
│
├── server/                 # AI 核心服务 (Python)
│   ├── app/
│   │   ├── main.py                   # 入口
│   │   ├── config.py                 # 配置
│   │   ├── core/
│   │   │   └── state.py              # 全局状态
│   │   ├── services/
│   │   │   ├── ai_adapter.py         # AI 适配器 (OpenAI/Claude)
│   │   │   └── decision_engine.py    # 决策引擎
│   │   ├── ws/
│   │   │   └── mc_ws_server.py       # WebSocket 服务器
│   │   └── api/
│   │       └── routes.py             # FastAPI 管理接口
│   ├── config/
│   │   └── .env.example
│   └── .env
│
├── web/
│   └── index.html           # Web 管理面板 (Vue 3)
│
└── start_server.bat         # 一键启动
```

## 快速开始

### 1. 前置要求

- Java 21+
- Python 3.10+
- Minecraft 1.21.1 + Fabric Loader 0.16+

### 2. 启动 AI 服务

```bash
# Windows
双击 start_server.bat

# 或手动
cd server
pip install -r requirements.txt  # 或看 start_server.bat 里的 pip install
python -m app.main
```

### 3. 配置 MOD

1. 安装 Fabric Loader 和 Fabric API
2. 把 `mod/build/libs/noribot-1.0.0.jar` 放到 `mods/` 文件夹
3. 启动 Minecraft，加入世界

MOD 会自动连接到 `ws://127.0.0.1:8765`

### 4. 打开管理面板

浏览器访问 `http://127.0.0.1:8080`

### 5. 配置 AI API

在管理面板的「设置」中填写 API Key（支持 OpenAI 兼容接口和 Anthropic Claude）

## 架构

```
┌─────────────────┐     WebSocket     ┌──────────────┐     HTTP/SSE     ┌──────────┐
│  Minecraft MOD   │ ◄──────────────► │  AI 服务      │ ◄─────────────► │  Web 面板 │
│  (Java/Fabric)   │  世界状态 / 动作  │  (Python)     │   REST/WS推送   │  (Vue 3) │
└─────────────────┘                   └──────┬───────┘                 └──────────┘
                                             │
                                             ▼
                                    ┌────────────────┐
                                    │   AI API        │
                                    │ (OpenAI/Claude) │
                                    └────────────────┘
```

## 功能

### MOD 侧
- 世界状态实时采集（玩家状态、附近实体、方块、世界信息）
- 聊天消息拦截与转发
- AI 动作执行（移动、视角、挖掘、放置、攻击等）
- 动作队列管理
- 自动重连

### AI 服务
- 多 AI 适配（OpenAI 兼容 / Anthropic / 本地模型）
- 智能决策引擎（根据世界状态 + 玩家消息生成动作）
- Token 消耗统计
- 日志记录
- 配置热更新

### Web 面板
- 实时仪表盘（Bot 状态、AI 消耗、延迟）
- 实时日志流
- 游戏聊天记录
- Bot 行为配置（性格、待机模式、跟随距离）
- API Key 管理

## 自定义说话风格

在管理面板中可以设置 Bot 性格：
- **友好** - 友善热情的伙伴
- **幽默** - 爱开玩笑
- **严肃** - 正式认真
- **傲娇** - 嘴上说不要
- **慵懒** - 懒散随意
- **勇敢** - 无所畏惧
- **谨慎** - 小心翼翼

## API 支持

| 提供商 | 说明 |
|--------|------|
| OpenAI | GPT-4o / GPT-4 / GPT-3.5 |
| 中转站 | 任何兼容 OpenAI 格式的 API |
| Anthropic | Claude 3.5 Sonnet 等 |
| 本地模型 | Ollama / LM Studio（OpenAI 兼容模式） |
