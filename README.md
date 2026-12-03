<div align="center">

# 畅看 · Cwatch

用 Go 构建的短视频项目，覆盖视频上传、转码、播放与社区互动。

<p>
  <img alt="Go 1.24.9" src="https://img.shields.io/badge/Go-1.24.9-00ADD8?style=flat-square&logo=go&logoColor=white" />
  <img alt="Gin" src="https://img.shields.io/badge/Web-Gin-7851D9?style=flat-square" />
  <img alt="Docker Compose" src="https://img.shields.io/badge/Deploy-Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white" />
</p>

<p>
  <a href="#界面预览">界面预览</a> ·
  <a href="#功能一览">功能一览</a> ·
  <a href="#技术架构">技术架构</a> ·
  <a href="#快速部署">快速部署</a> ·
  <a href="#本地运行">本地运行</a>
</p>

</div>

## 界面预览

### 发现首页

从视频卡片浏览内容，点击封面进入瀑布流播放，通过侧边栏切换热门与个人视频。

![Cwatch 发现首页运行截图](image.png)

### 登录与注册

<table>
  <tr><th width="50%">登录</th><th width="50%">注册</th></tr>
  <tr>
    <td align="center" valign="top"><img src="docs/images/login.png" alt="Cwatch 登录页面" width="360" /></td>
    <td align="center" valign="top"><img src="docs/images/register.png" alt="Cwatch 注册页面" width="360" /></td>
  </tr>
</table>

<sub>首页使用仓库已有的运行截图。登录与注册截图采集自当前代码在本机运行的前端页面。</sub>

## 功能一览

| 功能 | 体验与实现 |
| --- | --- |
| 视频浏览 | 封面卡片、瀑布流播放、上下切换、随机 Feed |
| 播放控制 | 播放与暂停、清晰度切换、HTTP Range 播放 |
| 点赞与评论 | 点赞、取消点赞、评论发表与删除，个人点赞状态独立查询 |
| 热门榜单 | 按累计点赞数每小时生成榜单，展示时读取当前计数 |
| 上传与转码 | 支持 MP4、WebM、MOV、AVI、MKV，单文件最大 500 MB，后台生成封面与转码产物 |
| 个人视频 | 查看已上传的视频、批量删除、失败转码重试 |
| 账户管理 | 注册、登录、登出，基于数据库会话校验身份 |

## 技术架构

前端使用原生 HTML、CSS 和 JavaScript，API 使用 Go、Gin 与 GORM。应用与中间件通过独立的 Docker Compose 网络连接。

```mermaid
flowchart LR
    Browser[浏览器] --> API[Go / Gin API]
    API <--> Redis[(Redis 缓存与回源锁)]
    API <--> MySQL[(MySQL 业务与任务数据)]
    API <--> MinIO[(MinIO 视频存储)]
    API --> MQ[RabbitMQ 任务投递]
    MQ --> Worker[Worker / FFmpeg]
    Worker <--> MySQL
    Worker <--> MinIO
```

| 组件 | 职责 |
| --- | --- |
| MySQL 8.0 | 用户、会话、视频、点赞关系、评论及持久化任务 |
| Redis | 视频列表与单视频点赞计数缓存，互斥回源锁 |
| RabbitMQ | 投递转码与清理任务，发布确认与消费确认 |
| MinIO | 保存原视频、封面和转码产物 |
| FFmpeg | 生成封面与多清晰度视频 |
| Docker Compose | 管理应用、中间件、内部网络和数据卷 |

<details>
<summary><strong>缓存、事务与任务处理流程</strong></summary>

- **点赞写入**。MySQL 短事务同时更新点赞关系和计数，联合唯一约束防止重复关系。事务提交后删除对应视频的计数缓存，接口返回当前计数和个人点赞状态。
- **计数读取**。批量读取 Redis，只为缺失的视频申请独立互斥锁，将获锁的视频合并查库。等待方轮询缓存，支持超时和取消。Lua 校验回填令牌及锁持有者，避免旧读请求重新填入已失效的计数。
- **列表读取**。首页前三页与热门榜详情使用 Redis 缓存，按查询参数设置互斥回源锁。回填时同时校验锁令牌和共享版本，上传确认、转码完成、视频删除会使列表缓存失效。
- **榜单生成**。后台每小时按累计点赞数生成前 100 个视频的有序 ID。页面展示时补齐视频信息和点赞数，名次随下一次榜单生成更新。
- **任务提交**。确认上传时，在更新视频状态的同一个事务里创建转码任务。发布器读取任务表，发送固定任务 ID，收到发布确认且消息已路由后记录投递时间。连接恢复后可重新投递。
- **任务执行**。Worker 用 MySQL 行锁领取任务，在租约内续期。任务状态和执行令牌控制重复投递及产物发布，完成或重试状态落库后再确认消息。临时失败最多执行四次，作者可手动重试失败的转码。
- **存储与清理**。新视频按创建时选定的存储位置保存，兼容已有本地媒体。删除视频时取消转码并登记清理任务，浏览器经 API 播放视频。
- **依赖故障**。Redis 超时后受并发上限保护回源 MySQL。RabbitMQ 未配置时轮询任务表。MinIO 未配置时使用本地媒体目录。Redis 互斥保护依赖 Redis 正常工作。

</details>

## 快速部署

在已有 Docker 和 Docker Compose 的服务器上，从项目根目录执行。

**1. 准备配置**

```sh
cp compose/.env.example compose/.env
```

编辑 `compose/.env`，为六个密码字段分别填写独立生成的十六进制密码。Linux 上可用 `openssl rand -hex 24` 生成，并用 `chmod 600 compose/.env` 限制配置文件的读取权限。

**2. 构建并启动**

```sh
docker compose --env-file compose/.env -f compose/docker-compose.yml build app minio
docker compose --env-file compose/.env -f compose/docker-compose.yml up -d --no-build
docker compose --env-file compose/.env -f compose/docker-compose.yml ps
```

**3. 打开项目**

浏览器访问 `http://服务器IP:8080/`，在云服务器安全组中放行配置的 HTTP 端口。

宿主机的 `CWATCH_HTTP_PORT` 默认是 `8080`，直接映射到应用容器的 `5000` 端口。MySQL、Redis、RabbitMQ 和 MinIO 在项目内部网络通信。MySQL、RabbitMQ 与 MinIO 的数据保存在独立数据卷中，Redis 缓存可以重建。部署多个项目时，分别设置 Compose 项目名和宿主机 HTTP 端口。

需要镜像或包下载代理时，可配置 `CWATCH_IMAGE_PREFIX`、`CWATCH_GOPROXY` 和 `CWATCH_APT_MIRROR`。

## 本地运行

准备 Go 1.24.9、可访问的 MySQL 8.0 数据库和 FFmpeg。Redis、RabbitMQ、MinIO 可以连接已有的远程实例。

1. 在已有 MySQL 实例中创建 `cwatch` 数据库，准备具有读写与建表权限的账号。
2. 从项目根目录设置环境变量并启动 API，以下为 PowerShell 示例。

```powershell
$env:CWATCH_DSN = 'cwatch:YOUR_PASSWORD@tcp(MYSQL_HOST:3306)/cwatch?parseTime=true&charset=utf8mb4&loc=UTC'
Set-Location backend
go run .
```

3. 打开 `http://127.0.0.1:5000/`。API 提供前端、接口和媒体访问，并自动迁移表结构。

本机已有工具链与依赖缓存时，可在运行前设置 `GOPROXY=off`、`GOSUMDB=off` 和 `GOTOOLCHAIN=local`，使用离线构建。

<details>
<summary><strong>环境变量与独立 Worker 配置</strong></summary>

| 环境变量 | 默认值 | 用途 |
| --- | --- | --- |
| `CWATCH_DSN` | 本机 `cwatch` 数据库 | MySQL DSN，包含账号、地址和库名 |
| `CWATCH_REDIS_URL` | 空 | `redis://` 或 `rediss://` 连接地址，支持 ACL 用户名和密码 |
| `CWATCH_RABBITMQ_URL` | 空 | `amqp://` 或 `amqps://` 连接地址 |
| `CWATCH_RABBITMQ_QUEUE` | `cwatch.video-tasks.v1` | 转码与清理任务的持久队列 |
| `CWATCH_MINIO_ENDPOINT` | 空 | MinIO API 地址，包含 `http://` 或 `https://` |
| `CWATCH_MINIO_ACCESS_KEY`、`CWATCH_MINIO_SECRET_KEY` | 空 | MinIO 凭据 |
| `CWATCH_MINIO_BUCKET` | `cwatch` | 允许读、写、列举和删除对象的存储桶 |
| `CWATCH_MINIO_REGION` | 空 | 对象存储区域，留空时由 SDK 查询 |
| `CWATCH_MEDIA_DIR` | `../data/media` | 本地媒体与暂存目录 |
| `CWATCH_WEB_DIR` | `../web` | 前端文件目录 |
| `CWATCH_ADDR` | `127.0.0.1:5000` | API 与前端监听地址 |
| `CWATCH_FFMPEG` | `ffmpeg` | FFmpeg 命令或可执行文件路径 |
| `CWATCH_WORKERS` | `1` | API 进程内 Worker 数，设为 `0` 可单独运行 Worker |
| `CWATCH_HTTP_PORT` | `8080` | Compose 部署时的宿主机访问端口 |

API 进程内默认启动一个 Worker。独立部署时将 API 的 `CWATCH_WORKERS` 设为 `0`，先启动 API 完成数据库迁移，再从 `worker` 目录执行 `go run .`。

API 与 Worker 使用相同的数据库和中间件配置。本地存储模式还需要共享媒体目录。

</details>

## 项目结构

```text
Cwatch/
├── backend/
│   ├── controllers/     HTTP 请求处理
│   ├── services/        业务服务
│   ├── models/          数据模型
│   ├── processing/      任务投递与执行
│   └── utils/           数据库、缓存、存储与事务
├── worker/              独立 Worker 入口
├── web/                 原生前端页面与静态资源
├── compose/             Docker 构建与部署配置
└── docs/images/         README 页面截图
```

<details>
<summary><strong>主要 API</strong></summary>

| 方法和路径 | 用途 |
| --- | --- |
| `POST /api/register`、`POST /api/login`、`POST /api/logout` | 注册、登录和登出 |
| `GET /api/videos`、`POST /api/videos/hot` | 视频列表与热门榜 |
| `POST /api/random-feed/next` | 随机浏览 |
| `POST /api/video/upload-url` → `PUT /api/video/upload/:videoid` → `POST /api/video/upload-complete` | 申请上传、上传文件、确认上传 |
| `POST /api/video/like`、`DELETE /api/video/like` | 点赞与取消点赞 |
| `POST /api/video/toggle-like` | 设置或切换点赞状态 |
| `GET /api/video/:videoid/comments` | 读取评论 |
| `POST /api/video/comment/:videoid`、`DELETE /api/video/comment/:commentid` | 发表与删除评论 |
| `GET /api/user/:userid/videos`、`POST /api/videos/delete` | 个人视频与批量删除 |
| `POST /api/video/retry-processing` | 作者重试失败转码，请求体为 `{"video_id": 1}` |

</details>

## 测试

在两个 Go 模块下分别运行。

```sh
cd backend
go test ./...
cd ../worker
go test ./...
```

缓存单元测试覆盖并发互斥回源、批量查询、旧值回填校验、失败释放锁、等待超时和取消。MySQL 并发集成测试通过 `CWATCH_TEST_DSN` 指定独立的空测试数据库，测试会创建表、测试用户和任务。

迁移已有数据库前应备份数据库与媒体目录。首次添加点赞唯一约束会合并重复关系并重算计数，旧对象存储中的历史视频需要从原文件备份恢复。
