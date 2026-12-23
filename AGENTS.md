# AGENTS.md

Agent guide for `oakwood-commons/scafctl-plugin-goscript`, a scafctl provider plugin exposing the `goscript` provider for inline Yaegi Go script execution.

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Build dist/scafctl-plugin-goscript (CGO_ENABLED=0)
scafctl run action test          # Run unit tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action format-check  # Fail if any Go file needs gofmt -s
scafctl run action lint          # Run golangci-lint run ./...
scafctl run action lint-fix      # Run golangci-lint run --fix ./...
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action clean         # Remove dist/, cover/, coverage.out
scafctl run action ci            # Full local gate: format-check, lint, test, build
~~~

Validate solution definitions after editing `actions.yaml` or `examples/solution.yaml`:

~~~bash
scafctl validate -f actions.yaml
scafctl validate -f examples/solution.yaml
~~~

To test `examples/solution.yaml` against a locally built binary before publishing:

~~~bash
scafctl run action build
scafctl build plugin --force --name goscript --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-goscript$(go env GOEXE)"
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Package Layout

- `cmd/scafctl-plugin-goscript/main.go`: Plugin entrypoint calling `sdkplugin.Serve(&goscript.Plugin{})`.
- `internal/goscript/provider.go`: `goscript.Plugin` implementation of the scafctl `ProviderPlugin` interface, schema definitions, Yaegi script execution, and `DescribeWhatIf`.
- `internal/goscript/provider_test.go`: Unit tests and benchmarks for `goscript.Plugin`.
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `renovate.json`: Repository Renovate overrides capping `github.com/traefik/yaegi` to stable `v0.x` releases.
- `examples/solution.yaml`: Minimal runnable example solution exercising the `goscript` provider.
- `examples/greeting/solution.yaml`: Additional greeting transformation example solution.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`, `CI / Validate`).
- `.github/workflows/release.yaml`: Calls `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` using built-in `GITHUB_TOKEN`.

## Key Invariants

- **Provider contract coherence**: `GetProviders`, `GetProviderDescriptor`, `ExecuteProvider`, `DescribeWhatIf`, `ConfigureProvider`, `ExecuteProviderStream`, `ExtractDependencies`, and `StopProvider` must agree on `ProviderName` (`"goscript"`), input schema (`script`, optional `data`), and capabilities (`CapabilityFrom`, `CapabilityTransform`, `CapabilityAction`). Every declared capability in `Descriptor.Capabilities` MUST have a matching entry in `Descriptor.OutputSchemas`.
- **Isolated Yaegi execution**: Each `ExecuteProvider` call creates a fresh Yaegi `interp.Interpreter`, loads `stdlib.Symbols`, and requires `func Run(input map[string]interface{}) (interface{}, error)`.
- **Side-effect-free WhatIf**: `DescribeWhatIf` validates `script` and `data` without evaluating user script code or mutating host state.
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s` clean, pass `golangci-lint` (`.golangci.yml`), `go mod tidy` with zero diff, and `govulncheck ./...` with zero reachable vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, `CI / Test`, and `CI / Validate`.
- Follow `REVIEW.md` for code review criteria.
