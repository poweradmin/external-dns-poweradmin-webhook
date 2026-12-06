# AGENTS.md

This file guides coding agents and contributors working in this repository.

## Project

ExternalDNS webhook provider for PowerAdmin. It implements the ExternalDNS webhook provider interface and manages DNS records through the PowerAdmin REST API v2. API v1 support was removed in 2.0.0.

## Layout

- `cmd/webhook/main.go`: entrypoint. Reads config from environment variables (`caarlos0/env`) and starts two HTTP servers: the webhook server (default `:8888`, endpoints `/`, `/records`, `/adjustendpoints`) and the metrics/health server (default `:8080`, endpoints `/healthz`, `/readyz`, `/metrics`).
- `internal/poweradmin/client.go`: HTTP client for the PowerAdmin API v2 (payloads are wrapped in a `data` field).
- `internal/poweradmin/provider.go`: implements `sigs.k8s.io/external-dns/provider.Provider` and converts between ExternalDNS endpoints and PowerAdmin records.
- `deploy/`: deployment manifests. `scripts/integration-test.sh`: check against a real PowerAdmin.

## Commands

```bash
make build          # binary, CGO_ENABLED=0, version via ldflags
make test           # go test -race with coverage
make lint           # golangci-lint
make fmt            # go fmt
make vet            # go vet
make run            # build and run locally
make docker-build   # Docker image
make integration-test   # against a real PowerAdmin, see scripts/integration-test.sh

go test -v -run TestFunctionName ./internal/poweradmin/
```

## Conventions

- Tests use `httptest.NewServer` to mock the PowerAdmin API (see `provider_test.go` for the v2 response format). Cover create, update, delete, multi-target records, domain filtering, dry-run and edge cases such as duplicate targets and TXT quoting. Keep unit tests offline.
- Provider behavior to keep: zone matching uses the longest suffix for nested zones; SOA records and apex NS records are skipped; MX priority is encoded in the target string (`"10 mail.example.com"`); TXT quotes are normalized for comparison but quoted content is submitted; supported types are A, AAAA, CNAME, TXT, MX, NS, SRV, PTR, CAA, LUA.
- `FlexBool` handles the API returning `disabled` as a JSON bool or an int (0/1). `RecordID` is string-backed and decodes JSON numbers (SQL backends) and strings (PowerDNS API backend). Path-escape record IDs in URLs, because encoded IDs can contain `/`.
- Client hardening, do not regress: redirects are refused with an error (a followed 3xx turns writes into silent no-op GETs), response reads are capped at 1 MiB, and record responses must contain a `record` object.
- Update the README compatibility table when support boundaries change (Go floor, backend support).
- Code comments: 2-3 lines at most.

## Releases and versioning

release-please owns versions and `CHANGELOG.md`. Do not edit them by hand.

- The module path is `.../external-dns-poweradmin-webhook/v2`. A 3.0.0 needs the `/v3` path in the same PR.
- A major release needs the squash subject to start with `feat!:`.
- When the `go` directive moves up, also bump the Dockerfile builder image (`golang:X-alpine@sha256`), the README table's Go column and golangci-lint `version:` in `.github/workflows/lint.yaml`. An old linter fails with "export data version N is greater than maximum supported version".

## Commits

- Conventional Commits, single-line title only, optional scope: `fix(provider): ...`. release-please reads them: `chore:`, `ci:`, `test:`, `style:` and `build:` commits do not release; `feat:` cuts a minor release and every other type (`fix:`, `deps:`, `docs:`, `refactor:`, `perf:`) a patch release.
- A Co-Authored-By trailer for an AI assistant is welcome.
