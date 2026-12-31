# DbGate（社区打包版）— TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-dbgate`，发布者：`LFY`）由第三方开发者基于开源项目 **DbGate（GPL-3.0）** 打包适配 TerraMaster TOS 7，**非官方出品**（Unofficial third-party package based on the open-source DbGate project, GNU GPL-3.0 License）。
>
> - 上游开源仓库：<https://github.com/dbgate/dbgate>（GNU General Public License v3.0）
> - 上游官方文档：<https://docs.dbgate.io/>（环境变量参考：<https://docs.dbgate.io/dbgate/customization/env-variables/index.html>）
> - 官方容器镜像：`dbgate/dbgate:7.4.0`（Docker Hub，Debian `node:22-slim`，支持 `linux/amd64` 与 `linux/arm64`，`config.ini` 版本号 `7.4.0` 与镜像标签完全一致）
> - **原样分发与镜像变体说明**：本打包工程仅原样引用上游 Docker Hub 官方镜像 `dbgate/dbgate:7.4.0`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。本包明确选用标准 Debian 版 `7.4.0`（而非 `7.4.0-alpine`），因为上游官方明确提示 Alpine 镜像不支持 SQLite 且缺少 `unixodbc` 与 `ca-certificates`，而标准 Debian 版完整支持 SQLite、DuckDB 与 `unixodbc`。

## 简介

DbGate 是一款现代化、跨平台的自托管 Web 数据库管理与 SQL 客户端工具，支持在浏览器中一站式管理多种关系型与 NoSQL 数据库，所有连接配置、SQL 脚本与查询历史均保存在您的本地 TerraMaster NAS 中：

- 广泛支持 **MySQL / MariaDB**、**PostgreSQL**、**SQL Server**、**SQLite**、**DuckDB**、**MongoDB**、**Redis**、**ClickHouse**、**Oracle** 等主流数据库引擎
- 提供数据表浏览编辑、外键导航、可视化查询设计器、SQL 自动补全与 ER 关系图
- 支持 CSV / Excel / JSON / NDJSON / SQL Dump 导入导出、结构对比与归档视图
- 核心数据库驱动与插件已预置在官方镜像中，支持 100% 离线启动

## 安全警告：默认无身份认证（重要）

> **⚠️ 安全警告（AnonymousAuthProvider）**：本打包配置严格遵循安全规范，**未硬编码任何默认密码或凭据**。在未配置认证环境变量时，DbGate 默认启用 `AnonymousAuthProvider`（**无身份认证**），任何能访问 NAS 端口 `18300` 的局域网设备均可直接进入并操作已保存的数据库连接！
>
> - **严禁在未开启认证的情况下将端口 `18300` 暴露至公网**。
> - 如需在共享局域网或公网使用，请在 TOS 容器环境变量中按需配置以下上游认证参数并配合 **HTTPS 反向代理**（切勿使用弱口令或硬编码默认密码）：
>   - **单用户登录**（启用内置 Web 登录表单 + JWT 会话）：
>     - `LOGIN=<用户名>`
>     - `PASSWORD=<强密码>`（或采用文件密文形式 `PASSWORD_FILE=/path/to/secret`）
>   - **多用户与细粒度权限**：
>     - `LOGIN_PASSWORD_<user>=<强密码>`
>     - `LOGIN_PERMISSIONS_<user>=<逗号分隔权限列表>`（可选）
>   - **可选 HTTP Basic Auth 模式**：
>     - `BASIC_AUTH=1`（设置后对 Web 与 API 启用浏览器原生 HTTP Basic Auth 质询；未设置时 `LOGIN`/`PASSWORD` 使用内置 Web 登录页与 JWT 认证）
>   - **全局权限与会话有效期**：
>     - `PERMISSIONS=<权限表达式>`、`TOKEN_LIFETIME=1d`（默认 `1d`）
> - **零硬编码密钥保障**：保存数据库连接密码所需的加密主密钥由 DbGate 在首次使用时通过 `crypto.randomBytes(32)` 自动随机生成并持久化至 `data/.key`；JWT 签名密钥同样在运行时自动生成，打包归档内不含任何静态密钥。

## 非 root 与离线启动架构设计

本包严格遵循 TerraMaster TOS 7 非 root 安全规范与 100% 离线启动要求，采用 **`dbgate/dbgate:7.4.0` + `user: "1000:1000"` + `command: ["node", "bundle.js", "--listen-api"]`**：

1. **原生非 root `user: "1000:1000"`（对应镜像内置 `node` UID/GID）**：
   - `node:22-slim` 基础镜像预置 UID/GID `1000:1000`（`node:node`），应用目录 `/home/dbgate-docker`（静态前端 `public/`、预置插件 `plugins/`、`node_modules/`）全部只读可读。
   - **绕过上游 `entrypoint.sh` 对 `/etc/hosts` 的 root 写入**：上游默认 `CMD ["/home/dbgate-docker/entrypoint.sh"]` 会尝试向 `/etc/hosts` 追加 `dockerhost` 记录，在非 root 下产生权限报错与 `ping` 启动延迟。本包直接设置 `command: ["node", "bundle.js", "--listen-api"]`（通过 `node:22-slim` 默认 `docker-entrypoint.sh` 的 `exec "$@"` 运行），零 root 写操作且直接响应 `SIGTERM`。
   - **数据路径完全约束在 `./data`**：显式配置 `WORKSPACE_DIR=/data` 与 `HOME=/data`，将所有连接配置、主密钥、日志、SQL 文件与插件全部落盘至 TOS 7 按 §9.6.1 自动 `chown` 为 `1000` 的 `./data` 挂载目录，不触碰 `/root/.dbgate`。
2. **100% 离线安全启动**：
   - 核心数据库驱动与插件已预打包在官方镜像内，无需在首次启动时执行 `npm install`。
   - 显式配置 `USAGE_ANALYTICS=false` 关闭使用遥测，监听非特权容器端口 `3000`（宿主机映射 `18300:3000`）。

## 安装要求与步骤

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装方式

1. 在 TOS 应用中心搜索 **DbGate（社区打包版）** 点击安装（或通过开发者工具加载对应架构的发布包 `lfy-dbgate-x86_64.tar.gz` / `lfy-dbgate-aarch64.tar.gz`）。
2. 系统将自动拉取 Docker Hub 官方镜像 `dbgate/dbgate:7.4.0`、创建 `./data` 目录并将属主设置为 `1000:1000`，随后启动容器。
3. **升级说明**：当前 TOS 7 平台的 Docker 应用不支持在线原地升级；升级版本时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有数据目录 `/Volume<N>/DockerAppData/lfy-dbgate/data`（含 `connections.jsonl`、`.key` 与保存的 SQL 文件）将自动保留。

> **发布提示（开发者，遵循 TOS 7 §15.2 规范）**：提交至 TerraMaster 开发者平台时，打包仓库必须为 **GitHub/Gitee 公开仓库**；请将构建产物 `lfy-dbgate-x86_64.tar.gz` 与 `lfy-dbgate-aarch64.tar.gz` 上传至仓库的 **Releases** 资产中（**切勿将 `.tar.gz` 提交到仓库根目录**），且单一 Release 中勿混放 `.deb` 与 `.tar.gz` 格式，并确保已发布的 Release 资产长期可用。

## 使用说明

1. 安装启动后，点击桌面图标或访问 `http://<您的NAS局域网IP>:18300`（新标签页打开）。
   - 本应用采用端口映射模式；非管理员 TOS 用户需经 NAS 管理员授权后方可在桌面看到应用入口。
2. 在左侧面板点击 **New connection** 添加您的 MySQL、PostgreSQL、SQLite、Redis、MongoDB 等数据库连接。
   - 如需管理本地 SQLite / DuckDB 文件，可将数据库文件放置在 `/Volume<N>/DockerAppData/lfy-dbgate/data/files/` 下并通过容器路径 `/data/files/...` 打开。
3. **公网访问建议**：务必先在容器环境变量中配置 `LOGIN` + `PASSWORD`（或 `PASSWORD_FILE` / 多用户 `LOGIN_PASSWORD_<user>`），再通过 TOS 反向代理或 Nginx / Caddy / Traefik 配置 **HTTPS 反向代理**（启用 WebSocket 转发）指向 `http://<您的NAS局域网IP>:18300`。
4. **数据备份**：定期备份 `/Volume<N>/DockerAppData/lfy-dbgate/data`（尤其保留 `connections.jsonl` 与用于解密已存凭据的 `.key` 文件）。

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `18300` | `3000` | TCP (HTTP) | DbGate Web 管理界面、API 与 `/health` 健康端点（公网访问请配置认证并前置 HTTPS 反向代理） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `18300` | 提供 DbGate Web UI 与 API 服务（桥接网络端口映射 `18300:3000`，未使用 `network_mode: host`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-dbgate/data` | 挂载至容器内 `/data`（`./data:/data`，`WORKSPACE_DIR=/data`、`HOME=/data`），持久化保存连接列表、加密主密钥、设置、查询历史、SQL 文件与日志 |
| 用户：`lfy-dbgate`（TOS 平台用户）/ `1000:1000`（容器内非 root `node:node` UID:GID） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动将 `./data` 属主设置为 `1000:1000` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

所有运行时持久化与缓存文件均严格写入 `/Volume<N>/DockerAppData/lfy-dbgate/data`（容器内 `/data`），不向宿主机 `/tmp`、`/etc`、`/usr` 等系统目录写入文件：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-dbgate/data/`） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `connections.jsonl` | 已保存的数据库连接定义（密码经 `.key` 加密） | JSON Lines | 用户添加连接时创建 | 较小（通常 < 1 MB） | 持久化：重启与重装均保留 |
| `.key` | 数据库凭据加密主密钥（32 字节随机生成） | 二进制/文本密钥 | 首次保存加密凭据时自动生成 | 固定 < 1 KB（请与 `connections.jsonl` 同步备份） | 持久化：重启与重装均保留 |
| `settings.json` | Web UI 与编辑器偏好设置 | JSON | 用户修改设置时创建 | < 1 MB | 持久化：重启与重装均保留 |
| `query-history.jsonl` | SQL 查询执行历史记录 | JSON Lines | 执行查询时写入 | 随查询量缓慢增长 | 持久化：重启与重装均保留 |
| `logs/`（`YYYY-MM-DD-HH-mm-<pid>.ndjson`） | DbGate 按日滚动应用日志 | NDJSON | 容器启动后写入 | 自动清理超过 7 天的历史日志 | 持久化：自动轮转清理 |
| `files/`（`sql/`、`sqlite/`、`duckdb/`、`shell/`） | 用户保存的 SQL 脚本、本地 SQLite/DuckDB 文件与脚本 | SQL / DB / JS | 启动初始化及用户保存文件时创建 | 随用户保存内容增长 | 持久化：重启与重装均保留 |
| `archive/default/`、`apps/` | 归档数据表与自定义应用视图 | JSONL / 元数据 | 使用归档/应用功能时按需创建 | 随用户导出归档增长，可于界面删除 | 持久化：重启与重装均保留 |
| `plugins/` | 用户额外安装的第三方插件目录（核心驱动已预置镜像） | Node 模块 | 用户手动安装扩展插件时按需创建 | 随安装插件增长 | 持久化：重启与重装均保留 |
| `uploads/`、`jsl/`、`run/` | 导入上传文件暂存、JSONL 流式查询缓存与运行时作业目录 | 临时数据 / JSONL | 执行导入、导出或查询作业时创建 | 作业完成后可回收或清理 | 临时/工作区运行时文件 |
| `cloud-files.jsonl`、`cloud-files-tags.txt`、`cloud-instance.txt`、`promo-widget.json`（可选） | 可选云同步或界面卡片本地缓存 | JSON / 文本 | 仅在使用对应功能时按需创建 | < 1 MB | 可选缓存文件 |
| 容器标准输出日志（Docker 日志驱动托管） | Node 服务启动与运行标准输出日志 | 结构化文本 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过容器管理器或 `docker logs lfy-dbgate` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}`：时区设置（支持覆盖）
  - `WORKSPACE_DIR=/data`：DbGate 工作区与持久化数据根目录
  - `HOME=/data`：将用户主目录定向至可写数据卷，避免非 root 写 `/root`
  - `USAGE_ANALYTICS=false`：关闭使用遥测，保障离线洁净运行
- **健康检查**：因 `node:22-slim` 基础镜像未预装 `curl`/`wget`，本包使用内置 Node.js 22 全局 `fetch()` 每 `30s` 探测 `http://127.0.0.1:3000/health`（`timeout: 5s`、`retries: 3`、`start_period: 20s`）：
  - 无认证或采用 Web 表单 JWT 认证（`LOGIN`/`PASSWORD`）时，`/health` 属于 `SKIP_AUTH_PATHS` 白名单直接返回 HTTP `200`；
  - 当用户主动开启 `BASIC_AUTH=1` 时，`express-basic-auth` 中间件先于 `/health` 拦截并返回 HTTP `401`，因此健康检查同时将 `200` 与 `401` 视为服务健康（`5xx` 或连接失败则判定不健康），避免开启 Basic Auth 后误报异常。
- **应用元数据**：通过 `x-app-meta.web` 声明 Web 访问入口（`port: 18300`，`protocol: http`）。

## 本地构建

在 `lfy-dbgate/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-dbgate
./build.sh
```

脚本将从 `src/` 读取源文件，自动去除 BOM 并将换行符规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出以下两个双架构安装归档（根目录仅包含 `config.ini`、`lfy-dbgate.lang`、`lfy-dbgate.svg`、`docker-compose.yml` 共 4 个 `0644` 常规文件，并自动完成完整性自检）：

- `dist/lfy-dbgate-x86_64.tar.gz`
- `dist/lfy-dbgate-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-dbgate-tos7/issues>
- 上游官方文档：<https://docs.dbgate.io/>
- 上游项目仓库：<https://github.com/dbgate/dbgate>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或联系维护者邮箱；与 DbGate 功能本身相关的问题请反馈至上游仓库。

## 更新日志

### 7.4.0
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构 Debian 镜像 `dbgate/dbgate:7.4.0`（完整支持 SQLite / DuckDB / unixodbc）
- 配置非 root 运行用户（`1000:1000`）、直接启动命令 `node bundle.js --listen-api`（绕过 root 写 `/etc/hosts`）、持久化目录 `./data:/data`（`WORKSPACE_DIR=/data`、`HOME=/data`）、关闭遥测 `USAGE_ANALYTICS=false`、端口映射 `18300:3000`、Node 22 原生 `/health` 健康检查（兼容 `BASIC_AUTH=1`）、`x-app-meta` 元数据与完整 26 语言 `lfy-dbgate.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **DbGate**（<https://github.com/dbgate/dbgate>，作者 `Jan Prochazka`）采用 **GNU General Public License v3.0 (GPL-3.0)** 开源，完整未删节的 GNU GPL-3.0 许可证全文附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `dbgate/dbgate:7.4.0` 镜像，未修改或重新编译任何上游 DbGate 源码或二进制文件；对应上游源码可在 <https://github.com/dbgate/dbgate>（tag `v7.4.0`）获取。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-dbgate-tos7/blob/main/PRIVACY.md

Third-party API disclosure: DbGate connects only to databases you configure, sending the queries you run. No other third-party APIs are called.
