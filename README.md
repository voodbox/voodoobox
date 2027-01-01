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
| **自建客户机** | 有常开 NAS 或 Linux 主机，希望在本机管理网盘授权 | [下载 Compose](https://raw.githubusercontent.com/voodbox/voodoobox/main/compose.yaml)，按[部署教程](#docker-部署自建客户机)启动客户机，授权 115 并设置目录。 |

完成网盘授权后，可以先**试收一集**。打开一部已有资源的剧集，选好版本和集数，确认收取。等「接收」显示成功，再到 115 的目标目录核对文件。要继续追更，回到作品详情订阅对应的季即可。

## Docker 部署自建客户机

**[下载 compose.yaml](https://raw.githubusercontent.com/voodbox/voodoobox/main/compose.yaml) · [查看配置](./compose.yaml) · [Docker Hub](https://hub.docker.com/r/voodoobox/voodoobox)**

托管用户可以跳过本节。自建用户需要一台常开的 **Linux amd64（x86-64）** NAS 或主机，安装 Docker 和 Docker Compose v2 或更高版本，并准备一个有效的自建注册码。

### 1. 下载配置，填入注册码

在 NAS 上新建一个空目录，将 [compose.yaml](./compose.yaml) 保存到里面。如果浏览器直接显示文件内容，可以右键点击上方下载链接，选择「链接另存为」。

打开文件，把**自建注册码**粘贴到 `STARTUP_CODE: ""` 的双引号内。其他设置可以保持默认，无需另建 `.env` 文件。

> [!IMPORTANT]
> 同一个自建注册码可以配对一台客户机、绑定一个 Telegram 账号，各一次，顺序不限。首次成功即开通会员。请在注册码和会员均有效时完成两步。托管注册码不能启动客户机。

<details>
<summary>可选 · 自己设置数据库密码</summary>

默认在首次建库时生成随机密码。如需自定，在**第一次启动前**修改 `postgres` 下的两行。

1. 删除 `POSTGRES_PASSWORD_FILE` 这一行。
2. 删除下一行 `POSTGRES_PASSWORD` 前的井号和紧随其后的空格，让它与 `POSTGRES_USER` 对齐，再在双引号里填入自己的密码。建议用密码管理器生成至少 24 位的随机字母和数字。

两项只能保留一项。数据库不开放网络端口，客户机通过本地套接字连接，无需修改 `DATABASE_URL`。此密码只用于初始化数据库账号，客户机管理密码在首次访问时另设。已有数据库不会因修改 Compose 而改密，详见 [PostgreSQL 镜像说明](https://github.com/docker-library/docs/blob/master/postgres/README.md#environment-variables)。

</details>

### 2. 启动并设置管理密码

通过 NAS 的 Compose 管理界面导入并启动项目，或在 `compose.yaml` 所在目录执行以下命令。

```sh
docker compose pull
docker compose up -d
docker compose ps
```

等到 `postgres` 显示 `healthy`、`client` 显示 `Up`，在可信局域网打开 **`http://NAS的局域网IP:18116`**，例如 `http://192.168.1.100:18116`。首次访问请立即设置至少 10 个字符的管理密码。请勿将管理端口转发到公网。

如果端口冲突，只需将 `18116:8116` 左侧的 `18116` 改为空闲端口，重新部署后用新端口访问。

### 3. 绑定 Telegram，授权 115

1. 在客户机「接收设置 → 服务机连接」确认已自动配对。如果之前没有填写启动码，可以在这里补填自建注册码。
2. 如果还没绑定 Telegram，打开 [@voodoobox_bot](https://t.me/voodoobox_bot) 的小程序，在「我的 → 兑换 / 绑定账号 → 注册账号」填入同一个注册码，或私聊机器人发送 `/register 你的注册码`。
3. 在客户机「接收设置 → 115 账号与目录」授权 115，选择接收目录并保存。
4. 在「资源发现」选择作品试收，打开「接收记录」查看结果，再到 115 的接收目录核对文件。

配对成功后，可将 `STARTUP_CODE` 清空为 `""` 并执行 `docker compose up -d`。只要保留原有数据目录，重启后就能继续使用。请勿分享填过注册码或密码的配置和截图。

### 4. 备份和更新

在原项目目录执行 `docker compose stop`，将 `compose.yaml`、`config/` 和 `database/` 一起备份并妥善保管。请务必保留 `config/master.key`，可跳过临时目录 `config/run/`。

备份完成后，在原目录执行以下命令更新客户机。日常更新无需重新下载配置文件或再次配对。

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
