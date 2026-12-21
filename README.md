# scafctl-plugin-goscript

Yaegi-backed Go script provider plugin for scafctl. Executes inline Go scripts
in resolver, transform, and workflow action phases.

## Installation

~~~bash
# Build from source using scafctl actions.yaml
scafctl run action build

# Or download from releases
gh release download --repo github.com/oakwood-commons/scafctl-plugin-goscript
~~~

## Usage

Declare the `goscript` plugin in `bundle.plugins` and reference the **goscript**
provider in resolvers, transforms, or workflow actions (see
[examples/solution.yaml](examples/solution.yaml) and
[examples/greeting/solution.yaml](examples/greeting/solution.yaml) for complete
runnable examples):

~~~yaml
bundle:
  plugins:
    - name: goscript
      kind: provider
      version: ">=0.1.0"

spec:
  resolvers:
    processData:
      resolve:
        with:
          - provider: goscript
            inputs:
              script: |
                package main

                import "strings"

                func Run(input map[string]interface{}) (interface{}, error) {
                	name, _ := input["name"].(string)
                	return map[string]interface{}{
                		"upper":  strings.ToUpper(name),
                		"length": len(name),
                	}, nil
                }
              data:
                name: hello
~~~

The script must define `func Run(input map[string]interface{}) (interface{}, error)`.
`script` is required and `data` is optional (must be a string-keyed map when set).
When used as a workflow `action`, `Run` should return a map containing `"success": true`
to match the `CapabilityAction` output schema.

## Sample Solutions

Runnable examples live in [examples/solution.yaml](examples/solution.yaml) and
[examples/greeting/solution.yaml](examples/greeting/solution.yaml):

~~~bash
# Build and register the current binary in the local catalog for testing
scafctl run action build
scafctl build plugin --force --name goscript --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-goscript$(go env GOEXE)"

# Validate and run the example solutions
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
scafctl run solution -f examples/greeting/solution.yaml
~~~

## Development

Tasks are defined in [actions.yaml](actions.yaml) and executed with `scafctl`:

~~~bash
# Run tests
scafctl run action test

# Run tests with coverage
scafctl run action test-cover

# Check formatting (gofmt -s)
scafctl run action format-check

# Run linter
scafctl run action lint

# Run linter with auto-fix
scafctl run action lint-fix

# Run benchmarks
scafctl run action bench

# Build plugin binary
scafctl run action build

# Clean build and coverage artifacts
scafctl run action clean

# Full local CI pipeline
scafctl run action ci
~~~

Tagged `v*` pushes run automated multi-platform GoReleaser builds, OCI catalog
publishing, keyless Cosign signing, and catalog index verification via
GitHub Actions using the built-in `GITHUB_TOKEN`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache-2.0 -- see [LICENSE](LICENSE) for details.
