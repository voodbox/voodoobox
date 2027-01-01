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

### 1. 配置客户机和 PostgreSQL

新装只需[下载 compose.yaml](https://raw.githubusercontent.com/voodbox/voodoobox/main/compose.yaml) 到空目录。文件使用 `voodoobox/voodoobox:latest` 和 `postgres:17.12-bookworm` 两个镜像。已有客户机请先看[升级步骤](#旧版客户机如何切换数据库连接)。

使用随附数据库时，**只填前两行的双引号**。账号和连接地址已有默认值，可以按需修改。

```yaml
STARTUP_CODE: ""                   # 自建注册码
POSTGRES_PASSWORD: &db_password "" # 自设数据库密码
POSTGRES_USER: &db_user voodoo     # 数据库账号
POSTGRES_HOST: "postgres:5432"     # 连接地址和端口
```

- **自建注册码**可用于首次启动及换机。留空时可在登录后手动配对。
- **密码**必填，建议用密码管理器生成至少 24 位随机字母和数字。`@`、`:` 和 `/` 可直接使用。一个美元符号写成 `$$`。
- **账号**默认为 `voodoo`，首次建库时会创建同名数据库。保留 `&db_user`、`&db_password` 及下方对应的引用，两个容器会自动共用账号和密码。
- **地址**默认走 Docker 桥接网络，数据库不映射到 NAS 端口。客户机根据这几项直接连接，无需另建文件或拼接连接串。

<details>
<summary>已有独立 PostgreSQL，只运行客户机</summary>

在可信内网准备一个专用空数据库，账号需有权在库中创建模式和表。当前连接不使用 TLS，请勿直接通过公网连接。

1. 删除 `postgres` 服务和 `client` 下的整个 `depends_on` 段，保留 `./config:/config`。
2. 在 `client` 的 `environment` 中填写现有账号、密码和从容器可达的数据库地址。这里的 `127.0.0.1` 指客户机容器自身。
3. 库名与账号不同，在同一层加上 `POSTGRES_DB`。例如，账号为 `media_owner`，库名为 `voodoo`，可使用下面的配置。

```yaml
environment:
  STARTUP_CODE: ""
  POSTGRES_HOST: "192.168.1.20:15432"
  POSTGRES_USER: "media_owner"
  POSTGRES_PASSWORD: ""
  POSTGRES_DB: "voodoo"
```

地址省略端口时使用 `5432`。也可以单独配置 `POSTGRES_PORT`，它优先于地址中的端口。独立数据库需要单独备份。

</details>

> [!IMPORTANT]
> 首次配对客户机和首次绑定 Telegram 顺序不限，任一步成功即开通会员，请在注册码和会员均有效时完成两步。原自建注册码之后仍可用于换机，请妥善保管。它只能首次绑定一个 Telegram 账号。托管注册码不能启动客户机。

### 2. 启动并设置管理密码

在 NAS 的 Compose 管理界面导入文件，拉取最新镜像并启动。使用命令行时，在 `compose.yaml` 所在目录执行以下命令。

```sh
docker compose pull
docker compose up -d
docker compose ps
```

使用随附数据库时，先等 `postgres` 显示 `healthy`。当 `client` 显示 `Up` 后，在可信局域网打开 **`http://NAS的局域网IP:18116`**，例如 `http://192.168.1.100:18116`。首次访问请立即设置至少 10 个字符的管理密码。请为后台和数据库使用不同的密码。请勿将管理端口转发到公网。

如果端口冲突，只需将 `18116:8116` 左侧的 `18116` 改为空闲端口，重新部署后用新端口访问。

### 3. 绑定 Telegram，授权 115

1. 在客户机「接收设置 → 服务机连接」确认已自动配对。如果之前没有填写启动码，可以在这里补填自建注册码。
2. 如果还没绑定 Telegram，打开 [@voodoobox_bot](https://t.me/voodoobox_bot) 的小程序，在「我的 → 兑换 / 绑定账号 → 注册账号」填入同一个注册码，或私聊机器人发送 `/register 你的注册码`。
3. 在客户机「接收设置 → 115 账号与目录」授权 115，选择接收目录并保存。
4. 在「资源发现」选择作品试收，打开「接收记录」查看结果，再到 115 的接收目录核对文件。

配对成功后，可将 `STARTUP_CODE` 清空为 `""` 并执行 `docker compose up -d`。只要保留原有数据目录，重启后就能继续使用。请勿分享填过注册码或密码的配置和截图。

### 换机或切回旧机

首次配对后，会员有效且原自建注册码未撤销时，可在新机的 `STARTUP_CODE` 填入原码，或在「接收设置 → 服务机连接」输入原码。不用先解绑、重新购买或另领临时码。切回旧机时，在旧机的同一页面输入原码并确认。

- **同一账号只允许一台客户机在线。** 新机成功接管时，旧机自动下线。两台机器同时使用相同配置时，后上线的实例接管也算换机。
- **任意连续 24 小时内最多成功换机两次。** 例如从 A 换到 B 再切回 A，已用完两次。超过上限会提示下次可换机时间，当前在线设备保持连接。
- 首次配对、正常重启、升级和断线重连不计次。重启或升级请先停止旧实例。
- 找不到原码时，已绑定 Telegram 的会员可在「我的 → 接收账号与目录」或私聊 [@voodoobox_bot](https://t.me/voodoobox_bot) 发送 `/pair` 领取 10 分钟单次临时配对码，与原码共用换机次数。

### 4. 备份和更新

在原项目目录执行 `docker compose stop`，备份 `compose.yaml` 和 `config/`。使用随附数据库时一并备份 `database/`。务必保留 `config/master.key`。配置文件含有数据库密码，请勿公开分享。

备份完成后，在原目录执行以下命令更新客户机。日常更新无需重新下载配置文件或再次配对。

```sh
docker compose pull client
docker compose up -d
```

### 旧版客户机如何切换数据库连接

已有客户机可以沿用原配置更新镜像。若要换成上面的精简模板，请先备份，再用原配置执行 `docker compose pull client`，确保已下载支持内置连接的新版镜像。**已有数据库的账号和密码不会随配置文件自动改变。**

**原配置含 `postgres:5432` 或 `&db_password`** 时，在新模板中沿用原来的数据库账号、密码、地址和库名。保留原项目名、端口和数据目录。已配对的客户机可将 `STARTUP_CODE` 留空。替换配置后执行 `docker compose up -d`，用原管理密码登录。

**原配置含 `host=/config/run`** 时，请先用原配置设置数据库密码。

1. 在原项目目录执行 `docker compose stop`，备份原配置、`config/` 和 `database/`。确认备份完成后再继续。
2. 仍用**原来的** Compose，执行 `docker compose up -d postgres`。等待数据库显示 `healthy`，再执行下面的命令。按提示输入两次新数据库密码，输入时不会显示字符。

   ```sh
   docker compose exec postgres psql -U voodoo -d voodoo -c '\password voodoo'
   ```

3. 确认改密成功后执行 `docker compose stop postgres`。将同一密码填到新版 `compose.yaml` 的 `&db_password` 后面，再替换原配置。保留原项目名、端口设置和两个数据目录。已配对的客户机请将 `STARTUP_CODE` 留空。
4. 执行 `docker compose up -d`，用原管理密码登录，确认配对状态和 115 接收目录。若出现数据库认证错误，先核对配置里的密码与刚才设置的密码是否一致，请勿删除 `database/`。

## 常见问题

**订阅后还没收到新集怎么办？**

先在小程序「接收」中查看任务状态。如果还没有符合偏好的资源，需要等待更新。已有任务时，请检查会员有效期、115 授权和接收目录。自建用户还需确认客户机在线。

**更换 NAS 时还能用原来的注册码吗？**

原注册码完成设备配对后不能重复使用。用已绑定的 Telegram 账号在「我的 → 接收账号与目录」生成设备配对码，或私聊 [@voodoobox_bot](https://t.me/voodoobox_bot) 发送 `/pair` 领取。在 10 分钟内将配对码填入新客户机的「服务机连接」。新设备配对成功后，原设备会断开。

**在哪里看更新或反馈问题？**

在[资源推送频道](https://t.me/voodoopo)查看资源更新，到[用户交流群](https://t.me/voodoobox)反馈使用问题。需要开通或续费时，请使用[会员订购入口](https://t.me/voodoogm_bot)。
