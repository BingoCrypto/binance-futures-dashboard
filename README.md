# 币安合约多策略实时监控面板 V2.0

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-3.x-orange.svg)
![Version](https://img.shields.io/badge/Version-V2.0-brightgreen.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

这是一个基于 Python Flask、Pandas 和 `pandas-ta` 构建的 Web 应用，用于实时监控币安（Binance）USDT 永续合约市场。V2.0 在原有实时监控、预设策略筛选、自定义规则警报、研究回测等功能基础上，完成了**统一数据契约、DataHub 读取入口、统一事件中心、事件总线框架、全引擎接入、v2 API 与前端数据工作台**升级，帮助你更稳定地发现潜在的交易机会并追踪数据质量。

> 对外发布名：**V2.0**（内部工程基线：V89，接口与数据字段保留 `V89` / `v89-*` 兼容标识）

## 🚀 运行截图 (Live Demo)

![img.png](img.png)


## ✨ 功能特性

- **全市场实时扫描**：自动获取币安所有 USDT 永续合约并进行监控，支持 1m / 5m 多周期。
- **高性能数据采集**：后端采用多线程并发处理，配合共享 SQLite、跨进程缓存、租约、fencing、REST Gate、WebSocket 行情与 OI 预热，大幅提升数据更新效率。
- **丰富的数据展示**：表格包含最新价格、24 小时涨跌幅、24 小时成交额等关键信息。
- **预设策略筛选**：内置六种常用技术分析策略，可一键筛选符合条件的币种：
  - `RSI 超卖` (< 30)
  - `RSI 超买` (> 70)
  - `MACD 金叉`
  - `MACD 死叉`
  - `跌破布林下轨`
  - `突破布林上轨`
- **强大的自定义规则引擎**：用户可自由组合**指标**（`价格`、`RSI`、`MACD线`）、**条件**（`>`、`<`）和**目标**（`自定义数值`、`布林带上/下轨`、`MACD信号线`）创建个性化警报。
- **交互式前端界面**：使用 `DataTables.js` 实现表格的**即时搜索**、**点击排序**和**分页**功能。
- **双重视觉警报**：符合预设策略的币种以**红色**高亮，符合自定义规则的币种以**蓝色**高亮。
- **可开关声音警报**：当有新的币种触发任一警报条件时，会播放提示音，该功能可随时开启或关闭。
- **多引擎异动与预警**：集成 V80 / V81 / V82 / V86 等监控与研究引擎，覆盖异常波动、严格异动分级、OI 异动、联动共振、派发风险与清算燃料等分析能力。
- **统一事件中心**：V80 / V81 / V82 / V86 历史事件统一迁移到 `event_data.sqlite3` 六表模型，新事件持续实时镜像，支持时间线、关系与数据引用查询。
- **数据质量监控**：所有行情数据按 `LIVE / STALE / MISSING / ERROR / DISABLED / ESTIMATED` 状态管理，可查看覆盖率、重复/孤儿事件计数和消费者延迟。
- **事件推送（可选）**：支持飞书群机器人等 Webhook 推送，凭据只通过本地环境变量或未提交文件提供，不进入代码仓库。

## 🆕 V2.0 升级亮点

1. **统一数据契约 `data_core/`**：统一币种、时间戳单位（显式 s/ms，不按长度猜测）、标准对象、校验器、数据目录和新鲜度计算。
2. **DataHub 唯一读取入口**：策略与研究模块统一通过 DataHub 读取，顺序为 cache → provider → repo；复用现有共享数据层，不另建抓取链路；快照只读、不补历史、不临时抓数。
3. **统一事件中心 `event_core/`**：六表模型（`event_registry`、`event_data_refs`、`event_relations`、`event_engine_map`、`event_migration_log`、`event_outbox`），UUID5 全局事件 ID，事件与 outbox 同事务写入；旧四库只读保留，幂等迁移。
4. **事件总线与分发框架**：进程内总线 + SQLite 持久化 + 跨进程版本轮询；去重键 `consumer + event_type + symbol + data_version`；单消费者异常隔离；重试 1s / 3s / 10s；行情事件可合并，`KLINE_CLOSED` 与预警事件不丢。
5. **全引擎接入**：`engine_registry.json` 登记 13 个引擎/模块；新增 `research_v89_adapter.py`；研究与回测模块统一接入，回测增加可选 `BT_AS_OF_MS` 防未来边界。
6. **v2 API 与前端数据工作台**：新增 `/api/v2/data/*`、`/api/v2/events/*`、`/api/v2/engines/*`、`/api/engines/health`；旧 `/api/*` 全部保留；前端新增 5 个数据功能区：全局总览、币种详情、统一事件中心、引擎运行状态、数据追踪。

## 🛠️ 技术栈

- **后端**：Python, Flask, Pandas, Pandas TA, Requests, SQLite
- **前端**：HTML, Bootstrap 5, jQuery, DataTables.js
- **并发模型**：`concurrent.futures.ThreadPoolExecutor` + 线程/进程安全 SQLite + 跨进程租约
- **数据存储**：SQLite（共享行情/状态库 + 统一事件库）+ WAL 模式
- **测试**：pytest（数据层、事件中心、API/前端集成与旧版本回归）

## 🔧 安装与启动

请确保您的系统已安装 Python 3.9+。

### 1. 克隆仓库

```bash
git clone https://github.com/siliyu/binance-futures-dashboard.git
cd binance-futures-dashboard
```

### 2. 创建并激活虚拟环境（推荐）

**Linux / macOS**：

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows**：

```powershell
python -m venv .venv
.venv\Scripts\activate
```

### 3. 安装依赖

```bash
pip install -r requirements.txt
```

> 如果您的 `numpy` 版本与 `pandas-ta` 冲突，请根据实际 Python 版本调整依赖版本或自行搜索解决方案。

### 4. 放置警报声音文件

在项目根目录下确认存在 `static` 文件夹，并将您选择的警报声音文件命名为 `alert.mp3` 放入其中。

### 5. 配置共享数据目录（可选但推荐）

如需将行情与事件持久化到本机共享 SQLite，可设置环境变量：

```powershell
# Windows PowerShell
$env:SHARED_DATA_DIR = "C:\CryptoMonitor\shared_data"
```

```bash
# Linux / macOS
export SHARED_DATA_DIR=/your/path/shared_data
```

未设置时默认使用项目目录下的 `shared_data`。

飞书机器人推送为可选项，凭据请仅通过本机环境变量或未提交的 `feishu_webhook.txt` 提供，**不要提交到 Git 仓库**：

```powershell
$env:FEISHU_WEBHOOK = "https://open.feishu.cn/open-apis/bot/v2/hook/<你的 Webhook>"
```

### 6. 运行应用

```bash
python app.py
```

默认监听 `127.0.0.1:5000`（可通过 `PORT` 环境变量修改）。Windows 下也可使用 `启动_5m.bat` 启动 5 分钟监控版（默认 5001 端口）。

### 7. 访问仪表盘

打开浏览器访问：

```text
http://127.0.0.1:5000
```

（5m 启动脚本对应 `http://127.0.0.1:5001`）首次加载时，后端需要几分钟完成第一次全市场扫描，请耐心等待。

## 📖 如何使用

- **预设策略筛选**：点击页面顶部的一排彩色按钮（如“RSI 超卖”、“MACD 金叉”），表格将立即筛选出符合该条件的币种。再次点击“显示全部”可恢复。
- **自定义警报规则**：
  1. 点击“自定义警报规则”将其展开。
  2. 点击“启用”开关。
  3. 依次选择您想要的指标、条件和比较目标/数值。
  4. 设置完成后，表格中符合您自定义规则的行将以蓝色高亮显示。
- **声音警报**：点击页面右上角的“警报声”开关，即可开启或关闭声音提示。
- **表格交互**：
  - 使用右上角的**搜索框**可以快速查找特定币种。
  - 点击**表头**（如“RSI (12h)”、“24h 涨跌”）可以对整个列表进行排序。
- **V2.0 数据工作台**：点击页面悬浮的数据入口，可查看：
  - **全局总览**：数据质量、覆盖率、事件中心规模
  - **币种详情**：单币种快照与字段状态
  - **统一事件中心**：事件流与时间线
  - **引擎运行状态**：13 个引擎心跳与配置
  - **数据追踪**：数据血缘与链路
- **数据接口示例**：

```bash
curl http://127.0.0.1:5001/api/monitor/status
curl http://127.0.0.1:5001/api/v2/data/quality
curl "http://127.0.0.1:5001/api/v2/data/snapshot?symbol=BTCUSDT"
curl "http://127.0.0.1:5001/api/v2/events/unified?limit=10"
curl http://127.0.0.1:5001/api/v2/engines/status
```

## 📁 项目结构

```text
binance-futures-dashboard/
├── app.py                     # Flask 后端主程序（V2.0 接线与旧 API 兼容）
├── requirements.txt           # Python 依赖包列表
├── engine_registry.json       # 13 个引擎/模块注册表
├── research_v89_adapter.py    # 研究/回测统一适配层
├── data_core/                 # 统一数据契约、DataHub、快照、事件总线框架
├── event_core/                # 统一事件中心：六表、仓储、迁移、outbox、查询
├── api/                       # /api/v2/* 接口蓝图
├── symbol_monitor.py          # 监控引擎（快照质量/指标）
├── history_repository.py      # 历史仓库（统一事件库优先 + 旧库回退）
├── engine_v80.py / engine_v81.py / engine_v82.py / engine_v861.py
├── research_v66.py / analysis_v67.py / signal_v68.py / signal_v69.py
├── replay_aux.py / backtest_v63.py / backtest_v64.py / backtest_v65.py
├── shared_market_data.py      # 共享行情缓存/SQLite/租约/REST Gate/WS
├── templates/
│   └── index.html             # 前端主页面 + 5 个 V2.0 数据功能区
├── static/
│   └── alert.mp3              # 警报声音文件
├── tests/
│   ├── data_core/             # 数据层测试
│   ├── event_core/            # 事件中心测试
│   ├── integration/           # API/前端/加速 soak 集成测试
│   └── test_*.py              # 旧版本回归测试
├── pytest.ini
├── V2.0版本详细说明.md
├── README.md
└── RELEASE_NOTES_v2.0.md
```

## ✅ 测试

```bash
python -m pytest tests -q
```

当前验收基线：**89 passed / 0 failed**；集成自检 `_v89_verify.py`：**PASS 28 / FAIL 0**。

> 说明：24h / 72h 长稳测试目前完成的是加速 soak 测试，真实时长长稳仍需在部署环境持续观察。

## 🔐 配置与安全

- 本地运行需要的 `feishu_webhook.txt`、发送状态、封禁状态、日志、SQLite 数据库、备份目录、`.venv` 均已写入 `.gitignore`，**不要提交到公开仓库**。
- 公开仓库前请确认没有真实 Webhook 地址、API Key、`app_secret`、`token`、个人绝对路径。
- 旧版本曾出现凭据暴露风险；如使用飞书机器人，请先到飞书后台重置 Webhook，再更新本机配置。
- 修改接口前请先阅读 `V2.0版本详细说明.md` 与 `RELEASE_NOTES_v2.0.md`。

## ⚠️ 免责声明

本项目仅用于技术学习和研究目的，所有数据和信号均来自币安 API，可能存在延迟或错误。所有监控结果、策略信号与回测结果**不构成任何投资建议**。加密货币合约交易具有高风险，据此操作，风险自负。

## 支持本项目  ————  您的支持是我更新下去的动力！

![weixin.png](weixin.png)![zhifubao.png](zhifubao.png)

## 联系QQ：1026304987

## 📄 许可证 (License)

本项目采用 [MIT License](https://opensource.org/licenses/MIT) 授权。

##  ☭ Github  ————  世界上最接近共产主义的地方！
