# external-dns-poweradmin-webhook

[![CI](https://github.com/poweradmin/external-dns-poweradmin-webhook/actions/workflows/test.yaml/badge.svg)](https://github.com/poweradmin/external-dns-poweradmin-webhook/actions/workflows/test.yaml)
[![Lint](https://github.com/poweradmin/external-dns-poweradmin-webhook/actions/workflows/lint.yaml/badge.svg)](https://github.com/poweradmin/external-dns-poweradmin-webhook/actions/workflows/lint.yaml)
[![Go Report Card](https://goreportcard.com/badge/github.com/poweradmin/external-dns-poweradmin-webhook)](https://goreportcard.com/report/github.com/poweradmin/external-dns-poweradmin-webhook)
[![GitHub Release](https://img.shields.io/github/v/release/poweradmin/external-dns-poweradmin-webhook)](https://github.com/poweradmin/external-dns-poweradmin-webhook/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A webhook provider for [ExternalDNS](https://github.com/kubernetes-sigs/external-dns) that integrates with [PowerAdmin](https://github.com/poweradmin/poweradmin) DNS management system.

## Features

- Full integration with the Poweradmin API v2
- Supports A, AAAA, CNAME, TXT, MX, NS, SRV, PTR, CAA, and LUA record types
- Domain filtering support
- Dry-run mode for testing
- Prometheus metrics endpoint
- Health check endpoints for Kubernetes probes

## Requirements

- Poweradmin 4.3.0 or later with the API enabled
- API key with appropriate permissions
- Kubernetes cluster (for deployment)
- ExternalDNS v0.20.0 or later

## Compatibility

> [!IMPORTANT]
> 2.0.0 removes API v1 support. See [Upgrading to 2.0.0](#upgrading-to-200).

| Webhook Version | PowerAdmin Version | Go | Notes |
|---|---|---|---|
| 2.0.7+ | 4.3.0+ (v2) | >= 1.27.5 | Go security fix |
| 2.0.3 - 2.0.6 | 4.3.0+ (v2) | >= 1.27.4 | Go security fix |
| 2.0.0 - 2.0.2 | 4.3.0+ (v2) | >= 1.27.3 | API v1 removed |
| 1.5.1 - 1.5.2 | 4.3.0 - 4.5.x (v2), 4.1.0 - 4.4.x (v1, deprecated) | >= 1.27.3 | Distroless Debian 13 |
| 1.5.0 | 4.3.0 - 4.5.x (v2), 4.1.0 - 4.4.x (v1, deprecated) | >= 1.27.0 | API v1 deprecated |
| 1.4.18 - 1.4.19 | 4.3.0 - 4.5.x (v2), 4.1.0 - 4.4.x (v1) | >= 1.27.0 | Go module updates |
| 1.4.7 - 1.4.17 | 4.3.0 - 4.5.x (v2), 4.1.0 - 4.4.x (v1) | >= 1.26.6 | Go security fixes |
| 1.4.0 - 1.4.6 | 4.3.0 - 4.4.x (v2), 4.1.0 - 4.4.x (v1) | >= 1.26.5 | Go security fixes; redirects refused |
| 1.2.6 - 1.3.0 | 4.3.0+ (v2), 4.1.0 - 4.4.x (v1) | >= 1.26.3 | Go security fix |
| 1.2.0 - 1.2.5 | 4.3.0+ (v2), 4.1.0 - 4.4.x (v1) | >= 1.23 | API v2 support |
| 1.0.0 - 1.1.2 | 4.1.0 - 4.2.x | >= 1.23 | Initial release |

### Upgrading to 2.0.0

1. Check that PowerAdmin is 4.3.0 or later with API v2 enabled. On 4.1.0 - 4.2.x, stay on 1.5.x.
2. Remove `POWERADMIN_API_VERSION=v1` from your deployment, or set it to `v2`. Any other
   value now stops the webhook at startup with `API v1 was removed in 2.0.0`.
3. Nothing else changes: the API key, domain filters and record handling work as in 1.5.x.

## Configuration

The webhook is configured via environment variables:

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `POWERADMIN_URL` | Yes | - | Base URL of your PowerAdmin instance |
| `POWERADMIN_API_KEY` | Yes | - | API key for authentication |
| `POWERADMIN_API_VERSION` | No | `v2` | API version; only `v2` is accepted |
| `DOMAIN_FILTER` | No | - | Comma-separated list of domains to manage |
| `EXCLUDE_DOMAIN_FILTER` | No | - | Comma-separated list of domains to exclude |
| `REGEXP_DOMAIN_FILTER` | No | - | Regex pattern for domain filtering |
| `SERVER_HOST` | No | `localhost` | Webhook server bind address |
| `SERVER_PORT` | No | `8888` | Webhook server port |
| `METRICS_HOST` | No | `0.0.0.0` | Metrics/health server bind address |
| `METRICS_PORT` | No | `8080` | Metrics/health server port |
| `SERVER_READ_TIMEOUT` | No | `5s` | HTTP server read timeout |
| `SERVER_WRITE_TIMEOUT` | No | `120s` | HTTP server write timeout; must exceed the time a full multi-zone records sweep can take against PowerAdmin |
| `LOG_LEVEL` | No | `info` | Log level (debug, info, warn, error) |
| `LOG_FORMAT` | No | `text` | Log format (text, json) |
| `DRY_RUN` | No | `false` | Enable dry-run mode |

## Building

### From Source

```bash
# Build the binary
make build

# Run tests
make test

# Build Docker image
make docker-build
```

### Docker

Pre-built images are available from:
- GitHub Container Registry: `ghcr.io/poweradmin/external-dns-poweradmin-webhook`
- Docker Hub: `docker.io/poweradmin/external-dns-poweradmin-webhook`

```bash
# Pull from GitHub Container Registry
docker pull ghcr.io/poweradmin/external-dns-poweradmin-webhook:latest

# Or pull from Docker Hub
docker pull poweradmin/external-dns-poweradmin-webhook:latest

# Build locally
docker build -t poweradmin/external-dns-poweradmin-webhook:latest .
```

## Deployment

### Helm

The recommended way to deploy is using the [ExternalDNS Helm chart](https://github.com/kubernetes-sigs/external-dns/tree/master/charts/external-dns).

Add the ExternalDNS Helm repository:

```shell
helm repo add external-dns https://kubernetes-sigs.github.io/external-dns/
helm repo update
```

Create a secret with your PowerAdmin credentials:

```shell
kubectl create namespace external-dns

kubectl create secret generic poweradmin-credentials \
  --from-literal=POWERADMIN_URL=https://poweradmin.example.com \
  --from-literal=POWERADMIN_API_KEY=your-api-key \
  -n external-dns
```

Create a Helm values file `external-dns-poweradmin-values.yaml`:

```yaml
policy: sync
sources:
  - service
  - ingress

provider:
  name: webhook
  webhook:
    image:
      repository: ghcr.io/poweradmin/external-dns-poweradmin-webhook
      tag: latest  # replace with a specific version
    env:
      - name: POWERADMIN_URL
        valueFrom:
          secretKeyRef:
            name: poweradmin-credentials
            key: POWERADMIN_URL
      - name: POWERADMIN_API_KEY
        valueFrom:
          secretKeyRef:
            name: poweradmin-credentials
            key: POWERADMIN_API_KEY
      - name: POWERADMIN_API_VERSION
        value: "v2"
      - name: DOMAIN_FILTER
        value: "example.com"  # replace with your domain(s)
      - name: SERVER_HOST
        value: "localhost"
    livenessProbe:
      httpGet:
        path: /healthz
        port: http-webhook
      initialDelaySeconds: 10
      timeoutSeconds: 5
    readinessProbe:
      httpGet:
        path: /readyz
        port: http-webhook
      initialDelaySeconds: 10
      timeoutSeconds: 5
```

Install ExternalDNS with Helm:

```shell
helm install external-dns-poweradmin external-dns/external-dns \
  -f external-dns-poweradmin-values.yaml \
  -n external-dns
```

### Kubernetes (manual)

Alternatively, you can deploy using raw manifests. The webhook runs as a sidecar container alongside ExternalDNS, using native sidecar support, which needs Kubernetes 1.29 or later.

1. Create a namespace:
```bash
kubectl create namespace external-dns
```

2. Create the secret with your PowerAdmin credentials:
```bash
kubectl create secret generic poweradmin-credentials \
  --from-literal=POWERADMIN_URL=https://poweradmin.example.com \
  --from-literal=POWERADMIN_API_KEY=your-api-key \
  -n external-dns
```

3. Apply the deployment (it does not contain the Secret, so the credentials from step 2 are kept):
```bash
kubectl apply -f deploy/kubernetes/deployment.yaml
```

### Upgrading ExternalDNS to v0.22 or later

ExternalDNS v0.22.0 (Helm chart 1.22.0) made two breaking changes:

- `--policy` (`policy` in the Helm values) is now required. The examples here use `sync`, which also deletes records; use `upsert-only` to never delete.
- The default annotation prefix changed from `external-dns.alpha.kubernetes.io/` to `external-dns.kubernetes.io/`. Annotations with the old prefix are ignored by default, and with `sync` their records can be deleted.

To keep using the old annotations, let ExternalDNS v0.23.0 or later read both prefixes. The manifest in `deploy/kubernetes` already does this. With Helm, add:

```yaml
extraArgs:
  - --enable-legacy-annotation-prefix
```

This flag is a migration aid that ExternalDNS plans to remove in a future release, so move your annotations to `external-dns.kubernetes.io/` when you can.

v0.22.0 does not have that flag. There, set `--annotation-prefix=external-dns.alpha.kubernetes.io/` instead, which reads only the old prefix.

### Local Testing

```bash
export POWERADMIN_URL=https://poweradmin.example.com
export POWERADMIN_API_KEY=your-api-key
export DOMAIN_FILTER=example.com

./external-dns-poweradmin-webhook
```

## API Endpoints

### Webhook Endpoints (localhost:8888)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Negotiate capabilities and return domain filter |
| `/records` | GET | Get current DNS records |
| `/records` | POST | Apply DNS record changes |
| `/adjustendpoints` | POST | Adjust endpoints before applying |

### Health/Metrics Endpoints (0.0.0.0:8080)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/healthz` | GET | Liveness probe |
| `/readyz` | GET | Readiness probe |
| `/metrics` | GET | Prometheus metrics |

## PowerAdmin API Requirements

The webhook uses PowerAdmin API v2 (PowerAdmin 4.3.0+).

Ensure your PowerAdmin instance has:

1. API enabled
2. An API key created with permissions to:
   - List zones
   - List records
   - Create records
   - Update records
   - Delete records

### Behavior notes

- `POWERADMIN_URL` must point directly at the PowerAdmin instance: HTTP redirects are
  refused rather than followed, since following them would silently convert write
  requests into GETs. If PowerAdmin redirects (e.g. HTTP→HTTPS or a trailing-slash
  rewrite), use the final URL.
- SOA records and NS records at a zone apex are never managed; ExternalDNS endpoints
  for them are dropped in `AdjustEndpoints` so they are not repeatedly retried.
- Records disabled in PowerAdmin are hidden from ExternalDNS. If ExternalDNS creates a
  record that already exists in disabled form, the existing record is re-enabled
  instead of duplicated.
- CNAME endpoints are limited to a single target; extra targets are trimmed.

### LUA records (GSLB)

LUA records (for GSLB use cases such as `pickclosest`, `ifurlup`, `ifportup`) are managed
verbatim: the record content is passed through unchanged in both directions, so content of
the form `A "ifurlup('https://example.com', {'192.0.2.1','198.51.100.1'})"` round-trips
byte-identical. To use them:

- On the PowerDNS server, set `enable-lua-record-updates=yes` so LUA records can be created
  and modified through the API, and enable
  [`enable-lua-records`](https://doc.powerdns.com/authoritative/settings.html#setting-enable-lua-records)
  (or the per-zone `ENABLE-LUA-RECORDS` metadata) so they are executed at query time.
- Add `LUA` to ExternalDNS's `--managed-record-types` (the defaults are `A`, `AAAA`, `CNAME`
  only), then declare records via the `DNSEndpoint` CRD with `recordType: LUA`.

## Development

### Project Structure

```
.
├── cmd/
│   └── webhook/
│       └── main.go           # Application entry point
├── internal/
│   └── poweradmin/
│       ├── client.go         # PowerAdmin API client
│       ├── client_test.go    # Client tests
│       ├── provider.go       # ExternalDNS provider implementation
│       └── provider_test.go  # Provider tests
├── deploy/
│   └── kubernetes/
│       └── deployment.yaml   # Kubernetes deployment manifest
├── Dockerfile
├── Makefile
├── go.mod
└── README.md
```

### Running Tests

```bash
make test
```

### Linting

```bash
make lint
```

## License

MIT License - see [LICENSE](LICENSE) for details.
