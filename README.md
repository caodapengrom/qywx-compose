# qywx 企业微信转发服务部署模板

本仓库只保存 `docker-compose.yml` 部署模板，不含任何源码或真实凭据。两个服务均使用公开镜像 `kukudemajia/qywx_api:latest`。

| 服务 | 网络 | 端口 | 用途 |
| --- | --- | --- | --- |
| `qywx_iyuu` | bridge | 容器 `5005` → 宿主 `5007` | 供 `hdsky_promo_guard` 等容器通过 `http://<NAS_IP>:5007/wechat` 推送通知 |
| `qywx_api` | host | 容器内 `5005` | 供同主机服务通过 `http://127.0.0.1:5005/wechat` 推送通知，例如 `wx_bridge` |

## 三步部署（飞牛 fnOS / 群晖 DSM 图形界面）

1. 在 NAS 的 Docker 管理中新建 **Compose 项目**，项目目录任选一个空文件夹，项目名称填 `qywx`。
2. 把下面这段内容粘贴到 compose 编辑器，替换所有 `改成...` 占位符：

```yaml
services:
  qywx_iyuu:
    image: kukudemajia/qywx_api:latest
    container_name: qywx_iyuu
    restart: always
    ports:
      - "5007:5005"
    environment:
      QYWX_SECRET_KEY: "改成iyuu通道密钥"
      QYWX_CORPID: "改成企业微信CorpID"
      QYWX_AGENTID: "改成iyuu通道AgentID"
      QYWX_SECRET: "改成企业微信应用Secret"
    logging:
      driver: json-file
      options:
        max-size: "100m"
        max-file: "5"

  qywx_api:
    image: kukudemajia/qywx_api:latest
    container_name: qywx_api
    restart: always
    network_mode: host
    environment:
      QYWX_SECRET_KEY: "改成api通道密钥"
      QYWX_CORPID: "改成企业微信CorpID"
      QYWX_AGENTID: "改成api通道AgentID"
      QYWX_SECRET: "改成企业微信应用Secret"
    logging:
      driver: json-file
      options:
        max-size: "100m"
        max-file: "5"
```

3. 点击「构建并启动」。若只需其中一个服务，删除另一个 `services` 条目即可。

## 参数说明

| 变量 | 含义 |
| --- | --- |
| `QYWX_CORPID` | 企业微信企业 ID |
| `QYWX_SECRET` | 企业微信自建应用 Secret |
| `QYWX_AGENTID` | 企业微信应用 ID，两个通道各自填写 |
| `QYWX_SECRET_KEY` | 调用 `/wechat` 接口时使用的密钥，两个通道各自填写 |

## 安全提示

本仓库所有凭据均为占位符，且不含企业 ID、应用 ID 或真实密钥。部署完成后请确认 `5007` 端口的访问范围，不要将企业微信 Secret 与密钥写入公开仓库。

## 命令行部署（可选）

```bash
# 先在同目录创建 .env 并填入上方四个密钥变量，再执行：
docker compose up -d
```
