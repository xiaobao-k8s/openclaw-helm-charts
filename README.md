# OpenClaw Helm Chart

This repository contains the Helm chart for deploying OpenClaw to Kubernetes.

## Prerequisites

- Kubernetes cluster
- Helm v3
- A StorageClass (only if `persistence.enabled=true`)

## Quick Start

Install the chart from this directory:

```bash
helm install openclaw . \
  --namespace openclaw --create-namespace \
  --set secrets.openclawGatewayToken='REPLACE_WITH_A_STRONG_TOKEN'
```

Verify:

```bash
kubectl -n openclaw get pods,svc
```

Uninstall:

```bash
helm uninstall openclaw -n openclaw
```

## Access

By default, the chart creates a `NodePort` Service exposing two ports:

- `service.port` (default `18789`): Gateway HTTP/HTTPS port
- `service.bridgePort` (default `18790`): Bridge port

If you keep the default `service.type=NodePort`, you can discover the assigned NodePorts:

```bash
kubectl -n openclaw get svc openclaw-openclaw -o wide
```

For local access without exposing NodePorts:

```bash
kubectl -n openclaw port-forward svc/openclaw-openclaw 18789:18789
```

## TLS Behavior (Default: Enabled)

- If `config.tls.enabled=true`, the container sets `NODE_EXTRA_CA_CERTS` to the gateway certificate path inside the data volume.
- If `config.tls.generateSelfSigned=true` (default), an initContainer generates a self-signed certificate and stores it under:
  - `/home/node/.openclaw/gateway/tls/gateway-cert.pem`
  - `/home/node/.openclaw/gateway/tls/gateway-key.pem`

## Configuration Bootstrap

The chart renders an `openclaw.json` into a ConfigMap and bootstraps it into the data volume on first start:

- Source: `/opt/openclaw-config/openclaw.json` (ConfigMap)
- Destination: `/home/node/.openclaw/openclaw.json` (PVC/emptyDir)

The bootstrap only copies the file if the destination does not already exist. If you change chart values later and want them to take effect, you must update the file stored in the volume (for example by deleting it from the PVC or recreating the PVCs).

## Ingress

This chart can optionally create an Ingress resource for the gateway HTTP/HTTPS port (`service.port`):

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

## Persistence

If `persistence.enabled=true` (default), the chart creates two PVCs:

- `<release>-openclaw-data`
- `<release>-openclaw-workspace`

Both PVCs use the same `persistence.size` and `persistence.storageClass`.

## Required Secret

`secrets.openclawGatewayToken` is required. The chart will fail to render if it is empty.

Example:

```bash
helm install openclaw . \
  --namespace openclaw --create-namespace \
  --set secrets.openclawGatewayToken="$(openssl rand -hex 32)"
```

## Values

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `replicaCount` | int | `1` | Number of replicas |
| `image.repository` | string | `registry.ao/openclaw/openclaw` | Image repository |
| `image.tag` | string | `local` | Image tag |
| `image.pullPolicy` | string | `IfNotPresent` | Image pull policy |
| `imagePullSecrets` | list | `[]` | Image pull secrets |
| `nameOverride` | string | `""` | Override chart name |
| `fullnameOverride` | string | `""` | Override full release name |
| `serviceAccount.create` | bool | `true` | Create ServiceAccount |
| `serviceAccount.annotations` | object | `{}` | ServiceAccount annotations |
| `serviceAccount.name` | string | `""` | ServiceAccount name (auto-generated if empty and `create=true`) |
| `podAnnotations` | object | `{}` | Pod annotations |
| `podSecurityContext.runAsUser` | int | `1000` | Pod user ID |
| `podSecurityContext.runAsGroup` | int | `1000` | Pod group ID |
| `podSecurityContext.fsGroup` | int | `1000` | FS group ID |
| `podSecurityContext.fsGroupChangePolicy` | string | `OnRootMismatch` | FS group change policy |
| `securityContext` | object | `{}` | Container security context |
| `service.type` | string | `NodePort` | Service type (`ClusterIP`, `NodePort`, `LoadBalancer`) |
| `service.port` | int | `18789` | Gateway port |
| `service.bridgePort` | int | `18790` | Bridge port |
| `service.nodePorts.http` | int\|null | `null` | Fixed NodePort for `http` (only when `service.type=NodePort`) |
| `service.nodePorts.bridge` | int\|null | `null` | Fixed NodePort for `bridge` (only when `service.type=NodePort`) |
| `resources.requests.cpu` | string | `1000m` | CPU request |
| `resources.requests.memory` | string | `2048Mi` | Memory request |
| `resources.limits.cpu` | string | `"6"` | CPU limit |
| `resources.limits.memory` | string | `12Gi` | Memory limit |
| `persistence.enabled` | bool | `true` | Enable PVCs |
| `persistence.accessMode` | string | `ReadWriteOnce` | PVC access mode |
| `persistence.size` | string | `20Gi` | PVC size (applies to both PVCs) |
| `persistence.storageClass` | string | `openclaw` | StorageClass name |
| `config.allowedOrigins` | list | `[]` | Allowed origins for the control UI |
| `config.enableChatCompletions` | bool | `true` | Enable chat completions endpoint |
| `config.controlUiDangerouslyAllowHostHeaderOriginFallback` | bool | `true` | Fallback origin logic when `allowedOrigins` is empty |
| `config.tls.enabled` | bool | `true` | Enable TLS |
| `config.tls.generateSelfSigned` | bool | `true` | Generate self-signed cert in an initContainer |
| `config.tls.certPath` | string | `/home/node/.openclaw/gateway/tls/gateway-cert.pem` | Certificate path |
| `config.tls.keyPath` | string | `/home/node/.openclaw/gateway/tls/gateway-key.pem` | Private key path |
| `ingress.enabled` | bool | `false` | Enable ingress |
| `ingress.className` | string | `""` | Ingress class name |
| `ingress.hosts` | list | `[{host: openclaw.example.com, paths: [{path: /, pathType: Prefix}]}]` | Ingress hosts and paths |
| `ingress.tls` | list | `[]` | Ingress TLS configuration |
| `plugins.feishu.maskBuiltIn` | bool | `true` | Mask the built-in Feishu extension shipped in the image |
| `env` | object | `{}` | Extra environment variables |
| `secrets.openclawGatewayToken` | string | `""` | Gateway auth token (required) |
| `secrets.openclawAllowInsecurePrivateWs` | string | `""` | Allow insecure private WebSocket (optional) |
| `secrets.claudeAiSessionKey` | string | `""` | Claude AI session key (optional) |
| `secrets.claudeWebSessionKey` | string | `""` | Claude web session key (optional) |
| `secrets.claudeWebCookie` | string | `""` | Claude web cookie (optional) |
