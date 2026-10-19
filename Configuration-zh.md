# 配置

> **注：** 本页为依据英文源文件的机器翻译，待人工校对；如有出入，以英文页面 [Configuration](Configuration) 为准。

GitWarden 按以下顺序解析设置：

1. 环境变量；
2. 位于 `$GW_DATA_DIR/config/gitwarden.toml`（或 `GW_CONFIG` 指定路径）的 TOML 文件；
3. 内置默认值。

在容器中，`GW_DATA_DIR` 默认为 `/data`。在源码检出目录中，应用默认值为 `./data`。`data/config/gitwarden.toml.example` 中的 TOML 示例展示了相同的分节和默认值。管理员密码是例外：它只从 `GW_ADMIN_PASSWORD` 读取，从不从 TOML 加载。

## 容器与进程设置

| 变量 | 默认值 | 含义 |
| --- | --- | --- |
| `GW_ADMIN_PASSWORD` | 必填 | WebUI 管理员密码。为空或仅含空白字符时启动失败。其他密码按原样保留，包括首尾空白。 |
| `GW_DATA_DIR` | 镜像中为 `/data`，否则为 `./data` | SQLite 数据库、本地档案、凭据和工作目录。 |
| `GW_CONFIG` | `$GW_DATA_DIR/config/gitwarden.toml` | 可选的 TOML 配置路径。 |
| `GW_PORT` | `8080` | WebUI 端口以及 Compose 主机/容器端口；两者默认均为 `8080`。 |
| `GW_TICK_SECONDS` | `30` | 调度器轮询节拍。必须大于零。 |
| `GW_WORKERS` | `2` | 调度器 worker 数量，范围 1 到 4。 |
| `GW_MIN_SYNC_MINUTES` | `5` | 任务可接受的最小间隔。允许的最小设置为 1。 |
| `GW_MIN_DISCOVERY_MINUTES` | `15` | 平台接入可接受的最小间隔。允许的最小设置为 1。 |
| `GW_STALL_MINUTES` | `10` | Git 操作在这么多分钟没有进度后停止。它不会限制仍有进度的运行。 |
| `GW_LOG_RETENTION_DAYS` | `90` | 运行与活动记录的保留期。至少为 1。 |

Compose 还会读取以下项目环境值：

| 变量 | 使用者 | 含义 |
| --- | --- | --- |
| `GW_BIND` | Compose | WebUI 端口映射的主机地址；默认为 `127.0.0.1`。 |
| `GW_IMAGE` | Compose | 镜像名称。默认为本地构建的 `gitwarden:local`。 |

`GW_BIND` 和 `GW_IMAGE` 是 Compose 插值输入，而非应用设置。Docker Compose 会加载项目目录中的 `.env`；Python 应用不会自动加载该文件。使用普通 Docker 时，用 `--env-file .env` 传入该文件，或自行导出变量。

## TOML 设置

当某项设置应随数据卷保留时，使用如 `/data/config/gitwarden.toml` 这样的文件：

```toml
[server]
port = 8080

[scheduler]
tick_seconds = 30
workers = 2
min_sync_minutes = 5
min_discovery_minutes = 15
stall_minutes = 10

[logs]
retention_days = 90
```

环境变量会覆盖对应的 TOML 值。无效的数字或超出校验范围的值会使启动停止，并给出说明性错误。在 WebUI 中保存时，任务的同步间隔和平台接入的发现间隔也必须满足所配置的最小值。

## 调度行为

手动创建的任务默认同步间隔为 60 分钟。平台发现的任务继承该接入的默认同步间隔，除非修改，否则为 60 分钟。平台发现默认也是 60 分钟。这些是任务/接入的取值；`GW_MIN_*` 设置是下限。

一次运行结束后，GitWarden 从运行结束时刻计算下一次到期时间。当近期成功运行耗时较长时，实际间隔可能大于配置值；重复失败会应用指数退避，最长 6 小时。一次成功运行会清除失败退避。有进度的 Git 操作可能运行数小时；`GW_STALL_MINUTES` 只检测无进度的停滞。

## 数据布局

应用数据目录包含：

```text
/data/
├── gitwarden.db          # SQLite metadata and logs
├── archives/*.git        # bare local Git archives
├── config/               # optional TOML configuration
└── work/                 # temporary credential and bundle work files
```

完整的本地恢复同时需要本地档案和 SQLite 数据库。凭据存储在数据库中，联系私有来源和目标时需要它们；请将数据卷和 `.env` 文件作为机密加以保护。

## WebUI 语言与日志

WebUI 默认以英文启动，并提供简体中文切换。每个任务都可以启用详细 Git 日志。出错时始终保留脱敏后的输出；只有启用详细日志时，成功的运行才会保留完整的脱敏 Git 输出。单条原始输出记录限制为 64 KiB。日志保留策略删除的是运行和活动记录，而不是保全事件、本地档案或 Git 对象。

---

源文件：docs/wiki/Configuration.md
