# Codex Task — BACKEND: ztnet-tools-server

## Purpose

Standalone Go backend that provides the OS-level automation endpoint required by
`ztnet-tools-ui` — specifically the Exit Node setup flow that cannot be performed
via the ZeroTier Controller API alone (iptables, sysctl, zerotier-cli join).

---

## Target Repository Structure
```
ztnet-tools-server/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml               # lint + test + build on every push + PR
│   │   ├── release.yml          # goreleaser on push to main after CI
│   │   ├── codeql.yml           # CodeQL Go analysis
│   │   ├── scorecard.yml        # OpenSSF Scorecard
│   │   └── dependency-review.yml
│   │
│   ├── CODEOWNERS
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
│
├── cmd/
│   └── server/
│       └── main.go              # entry: parse env/flags, wire deps, graceful serve + shutdown
│
├── internal/
│   ├── config/
│   │   └── config.go            # Config struct + LoadFromEnv()
│   │                            # Port       string  (BACKEND_PORT, default "3001")
│   │                            # BackendKey string  (BACKEND_KEY — auth, empty = dev open)
│   │                            # ZTHost     string  (ZT_HOST, default "http://localhost:9993")
│   │                            # AllowOrigin string (CORS_ORIGIN, default "*")
│   │
│   ├── handler/
│   │   ├── health.go            # GET /api/health
│   │   │                        # response: {"ok":true,"version":"<semver>","uptime":"..."}
│   │   └── exitnode.go          # POST /api/exit-node/setup
│   │                            # decode ExitNodeRequest
│   │                            # validate fields (nwid 16 hex, nodeId 10 hex, ztToken non-empty)
│   │                            # call service.Setup(ctx, req)
│   │                            # encode ExitNodeResponse or ExitNodeError
│   │
│   ├── service/
│   │   └── exitnode.go          # func Setup(ctx context.Context, req model.ExitNodeRequest)
│   │                            #         (model.ExitNodeResponse, error)
│   │                            #
│   │                            # Steps (each recorded in []StepResult):
│   │                            #
│   │                            # 1. join
│   │                            #    exec: zerotier-cli join {nwid}
│   │                            #    expect stdout contains "200 join OK"
│   │                            #
│   │                            # 2. authorize
│   │                            #    POST {ztHost}/controller/network/{nwid}/member/{nodeId}
│   │                            #    body: {"authorized":true}
│   │                            #    header: X-ZT1-AUTH: {ztToken}
│   │                            #    expect HTTP 200
│   │                            #
│   │                            # 3. wait_for_ip  (poll max 30s, tick 2s)
│   │                            #    exec: zerotier-cli listnetworks
│   │                            #    parse line for nwid, extract IP column
│   │                            #    wait until IP assigned; if gwIp set, wait for exact match
│   │                            #    store resolved IP back in response
│   │                            #
│   │                            # 4. ip_forward
│   │                            #    exec: sysctl -w net.ipv4.ip_forward=1
│   │                            #    idempotent: append "net.ipv4.ip_forward=1"
│   │                            #      to /etc/sysctl.conf only if not already present
│   │                            #
│   │                            # 5. detect_interfaces
│   │                            #    ZT_IF:  first match of zt[a-z0-9]+ in `ip link`
│   │                            #    WAN_IF: `ip route` → default line → 5th field
│   │                            #    if req.WANIface != "" → use it directly
│   │                            #
│   │                            # 6. iptables_nat
│   │                            #    check: iptables -t nat -C POSTROUTING -o {WAN_IF} -j MASQUERADE
│   │                            #    if not present → add rule; else status "skipped"
│   │                            #
│   │                            # 7. iptables_fwd_out
│   │                            #    check + add: iptables -A FORWARD -i {ZT_IF} -o {WAN_IF} -j ACCEPT
│   │                            #
│   │                            # 8. iptables_fwd_in
│   │                            #    check + add: iptables -A FORWARD -i {WAN_IF} -o {ZT_IF}
│   │                            #      -m state --state RELATED,ESTABLISHED -j ACCEPT
│   │                            #
│   │                            # 9. persist
│   │                            #    try: netfilter-persistent save
│   │                            #    fallback: iptables-save written to /etc/iptables/rules.v4
│   │                            #
│   │                            # Any step failure → return ExitNodeError{Step, Err}
│   │                            # Full success → return ExitNodeResponse{Steps}
│   │
│   ├── middleware/
│   │   ├── auth.go              # X-ZTNET-KEY header check against config.BackendKey
│   │   │                        # if BackendKey == "" → allow all (dev mode, log warning)
│   │   ├── cors.go              # Access-Control headers from config.AllowOrigin
│   │   ├── logger.go            # structured request log: method path status latency_ms
│   │   └── recover.go           # panic recovery → HTTP 500 + log stack trace
│   │
│   ├── exec/
│   │   └── run.go               # func Run(ctx, args ...string) (stdout, stderr string, err error)
│   │                            # exec.CommandContext, separate stdout/stderr buffers
│   │                            # timeout propagated from request context (60s ceiling)
│   │
│   ├── validator/
│   │   └── exitnode.go          # ValidateExitNodeRequest(req) error
│   │                            # nwid: exactly 16 hex chars
│   │                            # nodeId: exactly 10 hex chars
│   │                            # ztToken: non-empty
│   │                            # gwIp: valid IPv4 if non-empty
│   │                            # wanIface: alphanumeric + dash/dot, max 15 chars if non-empty
│   │
│   └── model/
│       └── exitnode.go          # All shared types:
│                                #
│                                # type ExitNodeRequest struct {
│                                #   NWID     string `json:"nwid"`
│                                #   NodeID   string `json:"nodeId"`
│                                #   GwIP     string `json:"gwIp"`
│                                #   ZTHost   string `json:"ztHost"`
│                                #   ZTToken  string `json:"ztToken"`
│                                #   WANIface string `json:"wanIface"`
│                                # }
│                                #
│                                # type StepResult struct {
│                                #   Step   string `json:"step"`
│                                #   Status string `json:"status"` // ok|skipped|error
│                                #   Output string `json:"output,omitempty"`
│                                # }
│                                #
│                                # type ExitNodeResponse struct {
│                                #   OK     bool         `json:"ok"`
│                                #   NWID   string       `json:"nwid"`
│                                #   NodeID string       `json:"nodeId"`
│                                #   GwIP   string       `json:"gwIp"`
│                                #   Steps  []StepResult `json:"steps"`
│                                # }
│                                #
│                                # type ExitNodeError struct {
│                                #   OK    bool   `json:"ok"`   // always false
│                                #   Step  string `json:"step"`
│                                #   Error string `json:"error"`
│                                # }
│
├── tests/
│   ├── unit/
│   │   ├── config_test.go
│   │   ├── validator_test.go    # table-driven tests for all validation rules
│   │   └── exec_run_test.go     # mock exec, test stdout/stderr capture + timeout
│   │
│   └── integration/
│       ├── health_test.go       # GET /api/health → 200 + body shape
│       └── exitnode_test.go     # POST /api/exit-node/setup with mock exec.Run
│                                # tests: missing auth, bad nwid, bad nodeId,
│                                #        step failure propagation, full success path
│
├── .goreleaser.yml              # multi-arch builds + GitHub Release assets
├── .golangci.yml                # linter config
├── Makefile
├── go.mod                       # module: github.com/yourorg/ztnet-tools-server
├── go.sum
├── CHANGELOG.md                 # auto-generated by goreleaser / git-chglog
├── LICENSE
└── README.md
```

---

## GitHub Actions Workflows

### `.github/workflows/ci.yml`
Trigger: `push` and `pull_request` → `main`, `develop`
```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - actions/checkout
      - actions/setup-go@v5 (go-version: "1.22", cache: true)
      - golangci-lint-action@v6
          args: --timeout=5m

  test:
    runs-on: ubuntu-latest
    steps:
      - actions/checkout
      - actions/setup-go@v5
      - go test ./... -race -coverprofile=coverage.out -covermode=atomic
      - codecov/codecov-action@v4
          files: coverage.out
          flags: backend

  build:
    needs: [lint, test]
    strategy:
      matrix:
        goos:   [linux, darwin]
        goarch: [amd64, arm64]
    steps:
      - actions/checkout
      - actions/setup-go@v5
      - run: |
          GOOS=${{ matrix.goos }} GOARCH=${{ matrix.goarch }} \
          go build -ldflags="-s -w \
            -X main.version=${{ github.sha }} \
            -X main.buildDate=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
          -o dist/server-${{ matrix.goos }}-${{ matrix.goarch }} \
          ./cmd/server
      - actions/upload-artifact (dist/)
```

### `.github/workflows/release.yml`
Trigger: `push` to `main` with tag `v*.*.*`
(semantic versioning tags created automatically by git-chglog + conventional commits,
OR triggered manually via `make tag`)
```yaml
jobs:
  goreleaser:
    runs-on: ubuntu-latest
    steps:
      - actions/checkout (fetch-depth: 0)
      - actions/setup-go@v5
      - goreleaser/goreleaser-action@v6
          args: release --clean
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

`.goreleaser.yml`:
```yaml
version: 2
builds:
  - id: server
    main: ./cmd/server
    binary: ztnet-server
    goos:   [linux, darwin]
    goarch: [amd64, arm64]
    ldflags:
      - -s -w
      - -X main.version={{.Version}}
      - -X main.buildDate={{.Date}}
      - -X main.commit={{.Commit}}

archives:
  - format: tar.gz
    name_template: "ztnet-server_{{ .Version }}_{{ .Os }}_{{ .Arch }}"

checksum:
  name_template: "checksums.txt"

changelog:
  use: git
  sort: asc
  filters:
    exclude: ['^docs:', '^ci:', '^chore:']

release:
  github:
    owner: yourorg
    name: ztnet-tools-server
  name_template: "v{{ .Version }}"
```

Makefile tag helper:
```makefile
tag:
	git-chglog --next-tag $(VERSION) -o CHANGELOG.md
	git add CHANGELOG.md
	git commit -m "chore(release): $(VERSION)"
	git tag -a $(VERSION) -m "Release $(VERSION)"
	git push origin main --tags
```

### `.github/workflows/codeql.yml`
Trigger: `push` to `main`, `pull_request` to `main`, `schedule` (weekly Monday 08:00 UTC)
```yaml
jobs:
  analyze:
    language: go
    steps:
      - actions/checkout
      - actions/setup-go@v5
      - github/codeql-action/init (languages: go)
      - github/codeql-action/autobuild
      - github/codeql-action/analyze (category: /language:go)
```

### `.github/workflows/scorecard.yml`
Trigger: `push` to `main`, `schedule` (weekly)
```yaml
jobs:
  analysis:
    steps:
      - actions/checkout (persist-credentials: false)
      - ossf/scorecard-action@v2
          results_file: scorecard.sarif
          results_format: sarif
          publish_results: true
      - actions/upload-artifact (scorecard.sarif)
      - github/codeql-action/upload-sarif (sarif_file: scorecard.sarif)
```

### `.github/workflows/dependency-review.yml`
Trigger: `pull_request`
```yaml
jobs:
  dependency-review:
    steps:
      - actions/checkout
      - actions/dependency-review-action@v4
          fail-on-severity: moderate
          deny-licenses: GPL-2.0, AGPL-3.0
```

---

## Makefile Targets
```makefile
.PHONY: dev build test lint fmt vet tidy tag

dev:
	go run ./cmd/server

build:
	go build -ldflags="-s -w -X main.version=dev" \
	  -o dist/ztnet-server ./cmd/server

test:
	go test ./... -race -cover

test-verbose:
	go test ./... -race -v -cover

lint:
	golangci-lint run ./...

fmt:
	gofmt -w .
	goimports -w .

vet:
	go vet ./...

tidy:
	go mod tidy

tag: ## Usage: make tag VERSION=v1.2.3
	git-chglog --next-tag $(VERSION) -o CHANGELOG.md
	git add CHANGELOG.md
	git commit -m "chore(release): $(VERSION)"
	git tag -a $(VERSION) -m "Release $(VERSION)"
	git push origin main --tags
```

---

## `.golangci.yml` (key linters)
```yaml
linters:
  enable:
    - errcheck
    - gosimple
    - govet
    - ineffassign
    - staticcheck
    - unused
    - gofmt
    - goimports
    - gosec          # security issues (G204 exec injection, G306 file perms …)
    - bodyclose      # unclosed HTTP response bodies
    - noctx          # http calls without context
    - prealloc
    - exhaustive
    - wrapcheck

linters-settings:
  gosec:
    excludes: []     # no exclusions — all rules active
  goimports:
    local-prefixes: github.com/yourorg/ztnet-tools-server
```

---

## API Reference

### `GET /api/health`
No auth required.

Response `200`:
```json
{ "ok": true, "version": "1.2.3", "uptime": "3h42m" }
```

---

### `POST /api/exit-node/setup`
Header: `X-ZTNET-KEY: <secret>` (required unless `BACKEND_KEY` env is empty)

Request body:
```json
{
  "nwid":     "a09acf0233abcdef",
  "nodeId":   "a1b2c3d4e5",
  "gwIp":     "192.168.192.1",
  "ztHost":   "http://localhost:9993",
  "ztToken":  "your-auth-token",
  "wanIface": "eth0"
}
```

Response `200`:
```json
{
  "ok":     true,
  "nwid":   "a09acf0233abcdef",
  "nodeId": "a1b2c3d4e5",
  "gwIp":   "192.168.192.1",
  "steps": [
    { "step": "join",            "status": "ok", "output": "200 join OK" },
    { "step": "authorize",       "status": "ok" },
    { "step": "wait_for_ip",     "status": "ok", "output": "192.168.192.1" },
    { "step": "ip_forward",      "status": "ok" },
    { "step": "detect_ifaces",   "status": "ok", "output": "zt=ztabcdef12 wan=eth0" },
    { "step": "iptables_nat",    "status": "ok" },
    { "step": "iptables_fwd_out","status": "ok" },
    { "step": "iptables_fwd_in", "status": "skipped" },
    { "step": "persist",         "status": "ok" }
  ]
}
```

Response `400` (validation failure):
```json
{ "ok": false, "step": "validate", "error": "nwid must be 16 hex characters" }
```

Response `401` (wrong key):
```json
{ "ok": false, "step": "auth", "error": "invalid or missing X-ZTNET-KEY" }
```

Response `500` (step failure):
```json
{ "ok": false, "step": "iptables_nat", "error": "exit status 1: Permission denied" }
```

---

## Go Rules

- Standard library only — no Gin, Echo, Fiber, Chi — use `net/http` + `http.ServeMux`
- Go 1.22+ pattern routing: `mux.HandleFunc("POST /api/exit-node/setup", h.Setup)`
- All exec calls use `exec.CommandContext(ctx, ...)` — context carries 60s deadline
- `internal/exec/run.go` captures stdout and stderr independently via `bytes.Buffer`
- iptables idempotency: use `-C` (check) before `-A` (append) — log "skipped" not error
- Graceful shutdown: `signal.NotifyContext(ctx, syscall.SIGINT, syscall.SIGTERM)`,
  `srv.Shutdown(shutdownCtx)` with 15s deadline
- All errors wrapped with `fmt.Errorf("step %s: %w", stepName, err)`
- Table-driven tests throughout (`[]struct{ name, input, want }`)
- Zero global state — everything injected via constructor or function arguments

---

## Constraints

- Backend binary must run as `root` or via `sudo` for iptables + sysctl — document clearly
- Default port `3001`, env `BACKEND_PORT`
- `README.md` must include:
  - Prerequisites (Go 1.22+, zerotier-one, iptables-persistent)
  - Dev run (`make dev`)
  - Production build + deploy (`make build`, `sudo ./dist/ztnet-server`)
  - Env vars table (`BACKEND_PORT`, `BACKEND_KEY`, `ZT_HOST`, `CORS_ORIGIN`)
  - Full API reference with example `curl` commands
  - CI/CD badge, Codecov badge, OpenSSF Scorecard badge
