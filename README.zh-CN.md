# OpenClaw Helm Chart

本仓库包含将 OpenClaw 部署到 Kubernetes 的 Helm Chart。

## 前置条件

- 可用的 Kubernetes 集群
- Helm v3
- StorageClass（仅当 `persistence.enabled=true` 时需要）

## 快速开始

在当前目录安装：

```bash
helm install openclaw . \
  --namespace openclaw --create-namespace \
  --set secrets.openclawGatewayToken='请替换为强随机Token'
```

验证：

```bash
kubectl -n openclaw get pods,svc
```

卸载：

```bash
helm uninstall openclaw -n openclaw
```

## 访问方式

默认创建 `NodePort` 类型 Service，并暴露两个端口：

- `service.port`（默认 `18789`）：Gateway 的 HTTP/HTTPS 端口
- `service.bridgePort`（默认 `18790`）：Bridge 端口

当 `service.type=NodePort` 时，可查看实际分配的 NodePort：

```bash
kubectl -n openclaw get svc openclaw-openclaw -o wide
```

不对外暴露的情况下，可本地端口转发访问：

```bash
kubectl -n openclaw port-forward svc/openclaw-openclaw 18789:18789
```

## TLS 行为（默认开启）

- 当 `config.tls.enabled=true` 时，容器会将 `NODE_EXTRA_CA_CERTS` 指向数据卷中的网关证书路径。
- 当 `config.tls.generateSelfSigned=true`（默认）时，initContainer 会生成自签名证书并存放在：
  - `/home/node/.openclaw/gateway/tls/gateway-cert.pem`
  - `/home/node/.openclaw/gateway/tls/gateway-key.pem`

## 配置引导（Bootstrap）

Chart 会将 `openclaw.json` 渲染到 ConfigMap，并在首次启动时引导到数据卷中：

- 来源：`/opt/openclaw-config/openclaw.json`（ConfigMap）
- 目标：`/home/node/.openclaw/openclaw.json`（PVC/emptyDir）

注意：引导逻辑仅在目标文件不存在时才会复制。如果你后续修改了 values 并希望配置生效，需要更新数据卷里的该文件（例如从 PVC 中删除该文件或重建 PVC）。

## Ingress

可选创建 Ingress（仅指向 Gateway 的 `service.port`）：

```yaml
ingress:
  enabled: true
  className: nginx
  hosts:
    - host: openclaw.example.com
      paths:
        - path: /
          pathType: Prefix
```

## 持久化

当 `persistence.enabled=true`（默认）时，会创建两个 PVC：

- `<release>-openclaw-data`
- `<release>-openclaw-workspace`

两个 PVC 共享同一套 `persistence.size` 与 `persistence.storageClass` 配置。

## 必填 Secret

`secrets.openclawGatewayToken` 为必填项；若为空，Chart 渲染会直接失败。

示例：

```bash
helm install openclaw . \
  --namespace openclaw --create-namespace \
  --set secrets.openclawGatewayToken="$(openssl rand -hex 32)"
```

## 参数说明

| Key | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `replicaCount` | int | `1` | 副本数 |
| `image.repository` | string | `registry.ao/openclaw/openclaw` | 镜像仓库 |
| `image.tag` | string | `local` | 镜像 Tag |
| `image.pullPolicy` | string | `IfNotPresent` | 拉取策略 |
| `imagePullSecrets` | list | `[]` | 拉取镜像的 Secret |
| `nameOverride` | string | `""` | 覆盖 Chart 名称 |
| `fullnameOverride` | string | `""` | 覆盖资源全名 |
| `serviceAccount.create` | bool | `true` | 是否创建 ServiceAccount |
| `serviceAccount.annotations` | object | `{}` | ServiceAccount 注解 |
| `serviceAccount.name` | string | `""` | ServiceAccount 名称（`create=true` 且为空时自动生成） |
| `podAnnotations` | object | `{}` | Pod 注解 |
| `podSecurityContext.runAsUser` | int | `1000` | Pod 用户 ID |
| `podSecurityContext.runAsGroup` | int | `1000` | Pod 组 ID |
| `podSecurityContext.fsGroup` | int | `1000` | FS 组 ID |
| `podSecurityContext.fsGroupChangePolicy` | string | `OnRootMismatch` | FS 组变更策略 |
| `securityContext` | object | `{}` | 容器安全上下文 |
| `service.type` | string | `NodePort` | Service 类型（`ClusterIP`/`NodePort`/`LoadBalancer`） |
| `service.port` | int | `18789` | Gateway 端口 |
| `service.bridgePort` | int | `18790` | Bridge 端口 |
| `service.nodePorts.http` | int\|null | `null` | 固定 http NodePort（仅 `NodePort` 生效） |
| `service.nodePorts.bridge` | int\|null | `null` | 固定 bridge NodePort（仅 `NodePort` 生效） |
| `resources.requests.cpu` | string | `1000m` | CPU Request |
| `resources.requests.memory` | string | `2048Mi` | Memory Request |
| `resources.limits.cpu` | string | `"6"` | CPU Limit |
| `resources.limits.memory` | string | `12Gi` | Memory Limit |
| `persistence.enabled` | bool | `true` | 是否启用 PVC |
| `persistence.accessMode` | string | `ReadWriteOnce` | 访问模式 |
| `persistence.size` | string | `20Gi` | PVC 大小（两个 PVC 共用） |
| `persistence.storageClass` | string | `openclaw` | StorageClass 名称 |
| `config.allowedOrigins` | list | `[]` | 控制台允许的 Origin 列表 |
| `config.enableChatCompletions` | bool | `true` | 启用 chat completions 接口 |
| `config.controlUiDangerouslyAllowHostHeaderOriginFallback` | bool | `true` | 当 `allowedOrigins` 为空时的回退 Origin 逻辑 |
| `config.tls.enabled` | bool | `true` | 是否启用 TLS |
| `config.tls.generateSelfSigned` | bool | `true` | 是否生成自签证书（initContainer） |
| `config.tls.certPath` | string | `/home/node/.openclaw/gateway/tls/gateway-cert.pem` | 证书路径 |
| `config.tls.keyPath` | string | `/home/node/.openclaw/gateway/tls/gateway-key.pem` | 私钥路径 |
| `ingress.enabled` | bool | `false` | 是否启用 Ingress |
| `ingress.className` | string | `""` | IngressClass 名称 |
| `ingress.hosts` | list | `[{host: openclaw.example.com, paths: [{path: /, pathType: Prefix}]}]` | Ingress 域名与路径 |
| `ingress.tls` | list | `[]` | Ingress TLS 配置 |
| `plugins.feishu.maskBuiltIn` | bool | `true` | 屏蔽镜像内置的飞书扩展 |
| `env` | object | `{}` | 额外环境变量 |
| `secrets.openclawGatewayToken` | string | `""` | Gateway 鉴权 Token（必填） |
| `secrets.openclawAllowInsecurePrivateWs` | string | `""` | 允许不安全私有 WS（可选） |
| `secrets.claudeAiSessionKey` | string | `""` | Claude AI Session Key（可选） |
| `secrets.claudeWebSessionKey` | string | `""` | Claude Web Session Key（可选） |
| `secrets.claudeWebCookie` | string | `""` | Claude Web Cookie（可选） |
