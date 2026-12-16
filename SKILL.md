---
name: animestrm-deploy
description: 在用户的 NAS 或 Linux 主机上用 Docker Compose 部署 AnimeSTRM（网盘影视整理成 STRM、Emby 刮削播放的中间件），并完成首次设置引导。当用户想安装、部署、升级 AnimeSTRM，或排查其部署问题时使用。
---

# AnimeSTRM 部署

你正在帮用户部署 AnimeSTRM：一个跑在 NAS 上的 Docker 中间件，把 115 / 夸克 / 阿里云盘里的影视整理成 STRM 文件，让 Emby / Jellyfin / Plex 像本地媒体库一样刮削、播放。官方文档：https://anistrm.vjujike.top/docs/ ，本文件与文档冲突时以文档为准。

## 安全边界（先读，先于一切步骤）

- **不索要任何凭据明文**：网盘 Cookie、网盘账号密码、TMDB 令牌、面板密码，一律让用户自己在 AnimeSTRM 面板或对应服务的界面里填写。你只告诉他填在哪一页，不经手、不回显、不写进任何文件。唯一例外是用户主动要求把 TMDB 令牌写进部署目录的 `.env`，此时只写 `.env`，不进 compose、不进日志回显。
- **不动用户已有的服务**：Emby、OpenList、PanSou 已在运行的，只读取它们的状态和路径，不改它们的配置、不重启它们。确需改动时先说明改什么、为什么，等用户点头。
- **不删数据**：`data/` 目录（配置、数据库、授权）永不删除、永不覆盖。升级只换镜像。任何 `rm`、`docker volume rm`、`docker compose down -v` 都禁止。
- **不猜路径**：媒体目录、下载目录的宿主机真实路径必须问用户或在机器上查证后与用户确认，禁止凭经验填 `/volume1/...` 就启动——路径写错是部署失败的第一大原因。
- **一步一验**：每步做完验证结果再下一步；验证失败停下来把报错原文和你的判断告诉用户，不要连环试错改配置。

## 第 0 步：确认环境

依次确认，缺什么补什么，补不了就停下来告诉用户：

1. Docker 与 Compose v2 可用：`docker version`、`docker compose version`。群晖用户可用 Container Manager 的「项目」功能代替命令行，流程相同。
2. 内存 512MB 以上（媒体库很大建议 1GB+）。
3. 配套服务现状，问用户：Emby / Jellyfin / Plex 是否已有（强烈推荐，没有也能装，但只能面板预览）；是否要用网盘功能（要则需 OpenList，见文档「OpenList 部署与挂载」）；是否要用网盘搜索（要则需 PanSou）。
4. 两个目录，问清并确认真实存在：
   - 部署目录：长期存放 compose 与 `data/`，如 `/volume1/docker/animestrm`。
   - 媒体目录：STRM 输出位置，Emby 要能扫到，如 `/volume1/video`。另有下载目录可一并映射。

## 第 1 步：写 docker-compose.yml

在部署目录创建（已存在则先读给用户看，确认是覆盖还是沿用）：

```yaml
services:
  animestrm-hub:
    image: remiliyaScarlet/anime-strm:latest
    pull_policy: always
    container_name: animestrm-hub
    ports:
      - "8098:8080"          # 左边是宿主机端口，可改；改了必须同步改 STRM_PORT
    volumes:
      - ./data:/app/data     # 应用数据整目录持久化，不要删
      - /volume1/video:/mnt/video          # 左侧改成用户确认的媒体目录
      - /volume1/downloads:/mnt/downloads  # 左侧改成用户确认的下载目录，没有可删此行
    environment:
      - TZ=Asia/Shanghai
      - STRM_PORT=8098       # 必须与 ports 左边一致，否则 Emby 点播连不上
    restart: unless-stopped
```

写完把文件内容展示给用户确认，尤其是三个宿主机路径和端口。端口 8098 被占时换一个空闲端口，两处同步改。

## 第 2 步：启动并验证

```bash
cd <部署目录>
docker compose up -d
docker compose logs --tail=50 animestrm-hub
curl -s http://127.0.0.1:8098/health
```

验证标准：容器状态 running、日志无持续报错、`/health` 返回成功。三项有一项不过，停下来报告，不要反复重启试错。

## 第 3 步：首次设置（引导用户操作，你不代填密码）

1. 让用户浏览器打开 `http://<设备IP>:8098`，首次进入会引导设置**面板访问密码**——用户自己设、自己保存（改密会让所有已登录设备失效）。
2. 引导用户在设置页确认媒体库目录（默认番剧 `/mnt/video/anime`、剧场版 `/mnt/video/movie`，与第 1 步映射对应）。
3. TMDB 令牌可选：用户有就让他在设置页填，没有跳过（只是少海报/简介补全）。
4. 在 Emby / Jellyfin 里新建媒体库，位置指到它自己视角下的同一媒体目录（番剧、剧场版各一库）。两个服务看到的路径可以不同，指对同一目录即可。
5. 要用网盘功能：按文档装 OpenList 并挂载网盘，再回 AnimeSTRM 面板按提示连接；网盘 Cookie 由用户在面板里填。版本说明：追番订阅、STRM 生成、Emby 联动、追番播放解析免费；网盘库/同步/播放与 MCP 是专业版（面板左下角徽标进授权页，可领 3 天试用）。

## 第 4 步：验收

- 面板能登录、设置页媒体目录与实际映射一致。
- 订阅一部番或转存一集（用户操作），媒体目录下生成 `.strm` 文件，Emby 扫描后出现条目并能播放。
- 把结果汇总报告用户：面板地址、部署目录、媒体目录、端口。

## 常见故障速查

| 症状 | 先查 |
| --- | --- |
| 面板打不开 | 容器是否 running、端口是否被占、防火墙 |
| Emby 扫不到 STRM | 媒体目录映射左侧路径是否真实存在、Emby 库位置是否指对目录 |
| Emby 能刮不能播 | `STRM_PORT` 与 ports 左边是否一致、STRM 里的地址设备是否可达 |
| 入库后 Emby 不刷新 | 路径映射与 Emby 联动设置，见文档「Emby 联动」与 FAQ |
| 网盘功能不可用 | OpenList 是否运行、挂载是否正常、是否已激活专业版/试用 |

排障先看文档 FAQ：https://anistrm.vjujike.top/docs/faq/ ，仍解决不了，把日志和现象整理好，建议用户到 GitHub Issues 反馈：https://github.com/remiliyaScarlet/anime-strm/issues

## 升级

```bash
cd <部署目录>
docker compose pull
docker compose up -d
curl -s http://127.0.0.1:8098/health
```

只换镜像，`data/` 不动。升级前把当前镜像版本告诉用户，升级后验证面板可登录。
