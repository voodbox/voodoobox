# VOODOO · 影视订阅与自动入盘

**[官网 voodoobox.top](https://voodoobox.top) · [打开 Telegram 小程序](https://t.me/voodoobox_bot) · [会员订购](https://t.me/voodoogm_bot) · [资源推送频道](https://t.me/voodoopo) · [用户交流群](https://t.me/voodoobox)**

VOODOO 帮你把想看的电影和剧集存进自己的 **115 网盘**。追剧时，订阅你想看的那一季，选好画质和接收目录。每当新一集有符合偏好的版本，VOODOO 就会自动保存，无需每周重复搜索。

想先看看操作流程，可以在[官网](https://voodoobox.top)试用演示账号。正式使用从 Telegram 小程序开始，**没有 NAS 也能用**。

## 功能特色

| 你想做什么 | 在 VOODOO 里怎么做 |
| --- | --- |
| 找片与选集 | 按片名搜索，或浏览豆瓣、TMDB 榜单。已有资源可按版本、季和集数选择，直接转存到 115。 |
| 追更与订阅 | 订阅一部电影或一季剧集。后续匹配的更新自动入盘，不占用搜索或手动获取次数。 |
| 优先接收喜欢的版本 | 在「接收偏好」里按分辨率、HDR、帧率等设置优先级。开启「自动洗版」后，可继续接收优先级更高的版本。 |
| 核对接收结果 | 在小程序「接收」中打开作品，逐集查看任务状态。自建用户还可在客户机「接收记录」里核对结果。 |
| 补齐 Emby 缺集 | 自建客户机连接 Emby 后，可在「缺集管理」中查找已经播出但媒体库里缺少的剧集，选择可用版本补齐。 |

## 开始使用

打开 [@voodoobox_bot](https://t.me/voodoobox_bot) 进入小程序，在「我的 → 兑换 / 绑定账号 → 注册账号」输入注册码。也可以私聊该机器人发送 `/register 你的注册码`。请勿在群里发送注册码。

接收方式由注册码决定。搜索、手动获取和订阅需要有效会员，具体权益和剩余额度可在「我的」中查看。

| 接收方式 | 适合谁 | 接下来怎么做 |
| --- | --- | --- |
| **托管接收** | 希望直接用手机操作，无需维护设备 | 在小程序「我的 → 接收账号与目录」扫码授权 115，选择接收目录并保存。关闭小程序后仍可自动接收。 |
| **自建客户机** | 有常开 NAS 或 Linux 主机，希望在本机管理网盘授权 | 按下方教程部署客户机，在客户机上授权 115、设置目录，并保持设备在线。 |

完成网盘授权后，可以先**试收一集**。打开一部已有资源的剧集，选好版本和集数，确认收取。等「接收」显示成功，再到 115 的目标目录核对文件。要继续追更，回到作品详情订阅对应的季即可。

## Docker 部署自建客户机

**托管用户可以跳过本节。** 自建用户请先准备以下三项。

- 一台常开的 NAS 或 Linux 主机。当前 [Docker Hub 客户机镜像](https://hub.docker.com/r/voodoobox/voodoobox) 支持 **Linux amd64（x86-64）**。
- 已安装的 Docker 和 [Docker Compose](https://docs.docker.com/compose/gettingstarted/)。
- 一个有效的自建注册码。

> [!IMPORTANT]
> 同一个自建注册码用于绑定一个 Telegram 账号和配对一台客户机，各一次，顺序不限。请在注册码和会员均有效时完成两步。托管注册码不能用于自建客户机。

### 1. 创建 Compose 项目

在 NAS 上新建一个空目录，例如 `voodoo`，将以下内容保存为 `compose.yaml`。把自建注册码填入 `STARTUP_CODE` 的双引号内，首次启动会自动配对。也可以留空，登录后再手动填写。

```yaml
name: voodoo-client
services:
  client:
    image: voodoobox/voodoobox:latest
    restart: unless-stopped
    ports:
      - "18116:8116"
    environment:
      STARTUP_CODE: ""
      DATABASE_URL: "host=/config/run user=voodoo dbname=voodoo"
    volumes:
      - ./config:/config
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:17.12-bookworm
    restart: unless-stopped
    network_mode: none
    command: ["postgres", "-c", "listen_addresses=", "-c", "unix_socket_permissions=0700"]
    environment:
      POSTGRES_USER: voodoo
      POSTGRES_DB: voodoo
      POSTGRES_PASSWORD_FILE: /proc/sys/kernel/random/uuid
    volumes:
      - ./database:/var/lib/postgresql/data
      - ./config/run:/var/run/postgresql
    healthcheck:
      test: ["CMD-SHELL", "grep -qx postgres /proc/1/comm && pg_isready -U voodoo -d voodoo"]
      interval: 5s
      timeout: 3s
      retries: 20
```

### 2. 启动服务

使用 NAS 的 Compose 管理界面导入并启动项目，或在 `compose.yaml` 所在目录执行以下命令。

```sh
docker compose pull
docker compose up -d
docker compose ps
```

等到 `postgres` 显示 `healthy`、`client` 显示 `Up`，再打开管理页。如果端口冲突，只需把 `18116:8116` 左侧的 `18116` 改成空闲端口，访问时也使用新端口。

### 3. 配对并授权 115

1. 在可信局域网中打开 `http://NAS的局域网IP:18116`，例如 `http://192.168.1.100:18116`，立即设置至少 10 个字符的管理密码。请勿将管理端口暴露到公网。
2. 在「接收设置 → 服务机连接」确认设备已绑定。如果部署时留空了启动码，在这里输入自建注册码完成配对。
3. 打开「接收设置 → 115 账号与目录」，授权自己的 115 账号，选择接收目录并保存。
4. 在「接收设置 → 接收偏好」设置版本优先级，然后从「资源发现」选择作品试收，前往「接收记录」查看结果。

配对成功后，可将 `STARTUP_CODE` 恢复为 `""` 并重新部署。保留原有数据目录，正常重启无需再次配对。不要分享含注册码的配置文件或截图。

### 4. 更新与备份

更新或迁移前，先在项目目录执行 `docker compose stop`，备份 `config/`（包括 `master.key`，可跳过 `run/`）和 `database/`。请妥善保管备份，保留原有目录及挂载路径。

完成备份后，在原项目目录执行以下命令更新客户机并启动服务。

```sh
docker compose pull client
docker compose up -d
```

## 常见问题

**订阅后还没收到新集怎么办？**

先在小程序「接收」中查看任务状态。如果还没有符合偏好的资源，需要等待更新。已有任务时，请检查会员有效期、115 授权和接收目录。自建用户还需确认客户机在线。

**更换 NAS 时还能用原来的注册码吗？**

原注册码完成设备配对后不能重复使用。用已绑定的 Telegram 账号在「我的 → 接收账号与目录」生成设备配对码，或私聊 [@voodoobox_bot](https://t.me/voodoobox_bot) 发送 `/pair` 领取。在 10 分钟内将配对码填入新客户机的「服务机连接」。新设备配对成功后，原设备会断开。

**在哪里看更新或反馈问题？**

在[资源推送频道](https://t.me/voodoopo)查看资源更新，到[用户交流群](https://t.me/voodoobox)反馈使用问题。需要开通或续费时，请使用[会员订购入口](https://t.me/voodoogm_bot)。
