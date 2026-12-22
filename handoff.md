# AegisFlow handoff

Read this first before touching the repo. It covers what the project is, where things live, how to build and ship, and the rules for working here.

Last updated: 2026-12-22, against `main` at `4bf10dd`.

## What it is

AegisFlow is a local-first policy gateway for AI coding agents, written in Go and shipped as a single binary. Agents route MCP tool calls through it. Each call becomes an `ActionEnvelope`, the tool policy engine decides allow, review, or block, review decisions go to an approval queue, and every decision is written to a signed evidence chain. It also proxies model API traffic (OpenAI-compatible and Anthropic Messages) with input and output content policies.

- Repo: https://github.com/saivedant169/AegisFlow
- License: Apache-2.0
- Module: `github.com/saivedant169/AegisFlow`
- Go: `go 1.26.10` in `go.mod` (needs 1.26.12, see Current state)
- First commit: 2026-03-24 (`982becd`, "Initial release: AegisFlow v0.1.0")
- Maintainer and sole code owner: @saivedant169 (`.github/CODEOWNERS`)

## Current state

- Latest published release: v0.9.0 (2026-08-18).
- v0.9.1 is prepared but not published. It is a corrective release: MCP identity binding, optional SQLite persistence, credential issuance disabled (`credentials.enabled: true` is rejected at load). See `docs/releases/v0.9.1.md` and `docs/releases/corrective-candidate.md`. `main` already carries the candidate behavior, so it differs from what v0.9.0 docs describe.
- CI is blocked by Go advisories. As of 2026-12-22 `govulncheck` reports GO-2026-6859, 7037, 7039, 7049, 7051 and 7052 (net/http, mime/multipart, golang.org/x/net). Fix: Go 1.26.12 (in `go.mod`, the Dockerfiles, and CONTRIBUTING) and `golang.org/x/net` v0.64.0. Every new PR fails the `test` job until that lands. Prior Go bumps for reference: #160, #169.
- Open PRs: Dependabot #180 (docker), #181 (go-runtime), #182 (actions). All three fail only because of the advisory above. Land the Go bump first, update-branch each one, wait for green, then review and merge.

## Layout

```
cmd/aegisflow/            gateway binary; main.go wires everything (providers, policy, MCP gateway, admin)
cmd/aegisctl/             CLI: verify evidence, simulate policy, manage plugins, usage, completions
cmd/aegisflow-operator/   Kubernetes operator
internal/mcpgw/           MCP gateway (port 8082, loopback by default)
internal/toolpolicy/      tool policy engine (globs via doublestar, default decision block)
internal/policy/          content policy for model traffic (keyword, regex, pii, wasm filters)
internal/approval/        approval queue (memory or SQLite)
internal/evidence/        signed session evidence chain
internal/audit/           audit log and verification
internal/admin/           admin API and dashboard (port 8081)
internal/gateway/         model API gateway (port 8080), streaming, request lifecycle
internal/provider/        openai, anthropic, azure_openai, bedrock, gemini, groq, mistral, ollama, together, mock
internal/middleware/      auth, RBAC, rate limit, CORS, metrics
internal/config/          config structs, defaults, validation
internal/operator/        operator reconciler
internal/{shellgate,sqlgate,httpgate,githubgate,sandbox,resource}/
                          experimental libraries, NOT wired into the binary
api/                      OpenAPI spec and CRD types
configs/                  aegisflow.yaml (default), demo.yaml, aegisflow.example.yaml (every option), policy-packs/
deployments/              docker compose, helm chart, CRDs, operator manifests, grafana
starter-kit/              PR-writer quickstart installer, editor setup guides, compose and helm for users
scripts/                  install.sh, e2e scripts, release metadata tooling, demos
tests/                    integration tests and helpers
docs/                     mkdocs site (architecture, runtime support, security, releases)
```

Ports: 8080 gateway, 8081 admin, 8082 MCP gateway. Note the server host defaults to `0.0.0.0`.

## Build and test

```bash
make build        # bin/aegisflow and bin/aegisctl
make run          # build and run with configs/aegisflow.yaml
make test         # go test ./... -v -race -count=1
make vuln         # govulncheck v1.7.0
make fmt-check    # gofmt -s
make lint         # golangci-lint
make e2e-cli      # needs python3
make smoke        # docker compose smoke test
```

What CI runs (`.github/workflows/ci.yaml`), in order: gofmt check, `go build ./...`, `scripts/test_release_metadata.py`, `scripts/test_install.sh`, govulncheck, race tests with coverage, `scripts/e2e_cli.py`, `scripts/e2e_approval_security.sh`, then a separate compose smoke job. Run the same locally before pushing. Other workflows: CodeQL, OpenSSF Scorecard, docker, docs, benchmark, release.

Releases are tag-driven. `scripts/release_metadata.py` validates that `CHANGELOG.md`, the Helm chart `version`/`appVersion`, and `docs/releases/vX.Y.Z.md` agree before the release workflow builds signed artifacts with SBOM and provenance. Prerelease tags are rejected.

## How work gets merged

- `main` is protected: 1 approving review, required checks, branch must be up to date.
- Branch names: `feature/...`, `fix/...`, `docs/...`.
- If a PR is BEHIND main, update it (`gh api -X PUT repos/saivedant169/AegisFlow/pulls/N/update-branch`), wait for CI, then merge. Don't skip CI.
- Squash merge (`gh pr merge N --squash`).
- Admin bypass only for the maintainer's own fix PRs when CI is blocked by something unrelated. Never for contributor or Dependabot PRs.
- Check that a PR is up to date with:
  `git fetch origin main -q && git fetch origin pull/N/head -q && git merge-base --is-ancestor origin/main FETCH_HEAD`
- Dependabot opens weekly grouped PRs for gomod, github-actions, and docker.

## Rules for agents working here

- Commits are authored as the maintainer (saivedant169). Do not add Co-Authored-By lines, AI mentions, or tool attribution to commits, PRs, or docs.
- Anything written for humans (review comments, PR text, issue replies) is short, casual, and plain. No em dashes or en dashes. No filler praise.
- Approvals are just "LGTM".
- Review comments go on the exact lines they are about, not in one big summary.
- Assignment or green-light comments on issues are one or two lines.
- Never commit or modify the maintainer's uncommitted work in the main checkout. Do your work in a separate `git worktree` and remove it when done.
- Draft emails and messages only. Never send anything on the maintainer's behalf without an explicit yes.
- Do the task that was asked. No extra refactors or unrequested opinions.
- Security issues go through `SECURITY.md` (private reporting). Do not post vulnerability details or exploit inputs in public issues, PRs, or docs.

## Things that look supported but aren't

Check this list before assuming a feature works end to end.

- `internal/shellgate`, `sqlgate`, `httpgate`, `githubgate`, `sandbox`, and `resource` are libraries with tests only. No live request path uses them. Tool policy rules with `protocol: shell|http|sql` are not evaluated by anything live.
- Runtime upstream credential issuance is disabled on `main`.
- `cache.backend: redis` and `rate_limit.backend: redis` are accepted by config but not used.
- `admin.token` exists in config but nothing reads it.
- Capability tickets can be issued from the admin API but nothing verifies them on execution.
- Supply-chain signature verification exists as code but isn't enforced when plugins load.
- Resilience backups write placeholder data.

## Good starting points

- Architecture: `docs/architecture.md`
- What is actually enforced: `docs/runtime-support.md`
- MCP identity and migration: `docs/mcp-identity.md`
- Threat model: `docs/security/THREAT_MODEL.md`
- Every config option: `configs/aegisflow.example.yaml`
- Request flow entry points: `cmd/aegisflow/main.go`, `internal/mcpgw/server.go` (`processToolCall`), `internal/gateway/lifecycle.go`
