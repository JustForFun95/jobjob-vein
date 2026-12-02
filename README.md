# jobjobvein

本机运行的职位采集服务，带浏览器管理页面；采集结果存 SQLite。

## 这个库有两套入口，给两种角色

| 角色 | 从哪进 | 读什么 | 干什么 |
|---|---|---|---|
| **人类** | 本文件 README | 「部署」+「使用」 | 装环境、启动服务、在管理页面点采集和裁决 |
| **AI agent** | `skill/` 目录 | `skill/SKILL.md`（权威）+ `skill/references/api.md` | 用命令行客户端调本机服务，不碰页面 |

两条路互不替代：

- 人类只需要看前两节，里面没有 agent 相关术语。
- agent 不需要照抄「部署」「使用」，服务启动和扫码登录都由人类完成；它只负责调接口、读结果。
- 本文件末尾的「给 Agent」只是速查，**真正以 `skill/SKILL.md` 为准**，两者冲突时按 SKILL.md 执行。

## 部署

需要 Python 3.12+。采集要连接本机调试浏览器，所以还要装 **Google Chrome**（Windows 标准安装路径；一键启动只找 `chrome.exe`）。仓库目录名就是包名，克隆后要从它的**上级目录**启动。

```bash
git clone https://github.com/JustForFun95/jobjob-vein.git jobjobvein
cd jobjobvein
python -m venv .venv
source .venv/bin/activate          # Windows Git Bash: source .venv/Scripts/activate
pip install fastapi==0.162.0 "uvicorn[standard]==0.54.0" python-multipart==0.0.32 httpx==0.28.1 DrissionPage==4.1.1.4
cd ..
python -m jobjobvein
```

打开 <http://127.0.0.1:8770/>。默认只监听 `127.0.0.1`，可用 `--host` 改；改端口用 `--port 8771`。

数据库不用另装：用 Python 自带的 sqlite3，首次启动自动建库和表。

改搜索词、城市、采集上限等：写一份 TOML 配置，用 `--config 路径` 或环境变量 `JOBJOBVEIN_CONFIG` 指定；不写就用内置默认值（关键词 `ai`、城市 `成都`、上限 100）。配置里 `data_dir` 等相对路径按**仓库目录的上级目录**解析（与启动时的工作目录无关）。

## 使用

页面四个页签：

- **来源**：填关键词、城市、条数上限，点「开始采集」；列表头显示进度并可停止，本次新增置顶标「新」。支持渠道/城市/状态/薪资/冲突筛选和排序，也可贴一条 BOSS 职位链接单条采集。
- **公司**：按公司查看来源与在招职位，可发起该公司职位采集。
- **待裁决**：字段级冲突逐字段对比，支持合并或采用。
- **任务**：采集任务列表、进度与逐条结果。

首次采集前点页面上的「启动浏览器」，在弹出的独立 Chrome 里扫码登录 BOSS。程序只读取页面，不代登录、不存 Cookie。Chrome 136+ 不允许在默认用户目录开调试端口，所以必须用独立目录；登录态留在上级目录的 `data/chrome-profile`。

数据落在上级目录的 `data/jobjobvein/`（`source.sqlite3` 与 `artifacts/`）。

## 给 Agent

你拿到这个仓库后按这一节接入。上面的「部署」「使用」是给人类手工操作的，你不需要照做。

**权威指令是 `skill/SKILL.md`**，包含完整工作流和失败处理；下面的命令只是快速上手。参数对不上时查 `skill/references/api.md`。

### 前提

- 服务由人类启动（在仓库上级目录执行 `python -m jobjobvein`），你不负责启动。
- 9222 调试浏览器需由人类扫码登录 BOSS，你不代登录、不读写 Cookie。
- 所有命令在 `skill/` 目录下执行：先 `cd skill`。

开始前必查：

```bash
python scripts/client.py ready     # 输出 can_collect: true 才能采集
```

未就绪时告诉人类去启动浏览器并扫码登录，**不要重试采集，也不要声称已登录**。

### 常用命令

```bash
python scripts/client.py collect --keyword AI --cities 成都 --max-candidates 100
python scripts/client.py wait <task_id>
python scripts/client.py results <task_id>
```

另有 `sources` / `source` / `companies` / `company` / `company-collect` / `conflicts` / `conflict` / `decide` / `recollect` / `stop` / `task`。改过服务端口时用 `--base http://127.0.0.1:<端口>`。

### 边界

- 「已发起采集」不等于「数据已入库」，只有 `results` 里查到才算。
- 冲突裁决必须人类拍板，你不自行 `decide`。
- 连不上服务时提示人类启动，不要猜端口；客户端默认连 `127.0.0.1:8770`。

## 目录结构

```text
jobjobvein/                 仓库根目录（也是 Python 包名）
├── __main__.py             启动入口
├── api.py                  HTTP 接口
├── service.py              任务登记、执行、停止、冲突裁决
├── sources.py              同来源判定、字段比对与合并
├── normalization.py        字段规范化
├── config.py               配置加载
├── errors.py               失败分类
├── adapters/               boss（调试浏览器）、manual（手工录入）
├── storage/                SQLite 与原件文件
├── web/index.html          管理页面（单文件，无构建）
├── skill/                  给 AI agent 用的 Skill
│   ├── SKILL.md            权威工作流
│   ├── scripts/client.py   命令行客户端（纯标准库）
│   └── references/api.md   接口参数参考
└── README.md
```

数据目录 `data/`、本地配置和原件都不在仓库里，由程序运行时生成。
