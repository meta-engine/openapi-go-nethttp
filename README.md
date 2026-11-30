# MetaEngine OpenAPI Go net/http

<!-- metaengine:distribution -->
[Package guide](https://www.metaengine.eu/packages/openapi-go-nethttp) · [Go module](https://pkg.go.dev/github.com/meta-engine/metaengine-openapi-go-nethttp) · [Native releases](https://github.com/meta-engine/metaengine-openapi-go-nethttp/releases) · [NuGet engine](https://www.nuget.org/packages/MetaEngine.Go.OpenApi.NetHttp)

## Pinned MetaEngine CLI

For `openapi/go-nethttp` on linux-arm64, linux-x64, osx-arm64, osx-x64, win-x64, install the MetaEngine CLI into your project. Commit the npm lockfile with the generator configuration.

```sh
npm install --save-dev --save-exact @metaengine/cli@0.1.1
```

Use the repository-local `./node_modules/.bin/metaengine` command.
<!-- /metaengine:distribution -->

For the installable generator, see the [canonical Go module](https://pkg.go.dev/github.com/meta-engine/metaengine-openapi-go-nethttp) and the [MetaEngine OpenAPI Go net/http package guide](https://www.metaengine.eu/packages/openapi-go-nethttp).

[![GitHub release](https://img.shields.io/github/v/release/meta-engine/metaengine-openapi-go-nethttp)](https://github.com/meta-engine/metaengine-openapi-go-nethttp/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Generate Go net/http services and models from OpenAPI/Swagger specifications.**

Pure standard library, no frameworks. Perfect for Go projects that want type-safe API clients without third-party dependencies.

---

## Quick Links

- [Native Go releases](https://github.com/meta-engine/metaengine-openapi-go-nethttp/releases)
- **NuGet Package**: [MetaEngine.Go.OpenApi.NetHttp](https://www.nuget.org/packages/MetaEngine.Go.OpenApi.NetHttp)
- **Website**: [metaengine.eu](https://www.metaengine.eu)

---

## Features

- ✅ **Go net/http** - Pure standard library HTTP client, no frameworks
- ✅ **context.Context** - Context support for all service methods
- ✅ **Pointers** - Pointer types for optional fields
- ✅ **HTTP QUERY** - Generate clients for `QUERY` operations in OpenAPI 3.2, including JSON request bodies
- ✅ **Authentication** - Bearer token, basic auth, custom headers
- ✅ **Retries** - Built-in retry support with configurable max attempts
- ✅ **Go doc** - Optional documentation comment generation
- ✅ **Tag Filtering** - Generate only the endpoints you need

---

## Installation

```sh
go install github.com/meta-engine/metaengine-openapi-go-nethttp@v1.1.0
```

On first use, the command downloads and verifies a self-contained executable for your platform. [Platform downloads](https://github.com/meta-engine/metaengine-openapi-go-nethttp/releases/tag/v1.1.0)

---

## Requirements

Use Go 1.21 or later with `go install`. The generator bundles the runtime it needs.

---

## Quick Start

### Recommended Setup

```sh
metaengine-openapi-go-nethttp api.yaml ./internal/api github.com/company/project client \
  --documentation
```

### More Examples

```bash
# From URL
metaengine-openapi-go-nethttp https://api.example.com/openapi.json ./internal/api github.com/company/project client

# Filter by OpenAPI tags
metaengine-openapi-go-nethttp api.yaml ./internal/api github.com/company/project client \
  --include-tags users,auth

# With bearer auth from environment variable
metaengine-openapi-go-nethttp api.yaml ./internal/api github.com/company/project client \
  --bearer-auth API_TOKEN \
  --base-url-env API_BASE_URL

# With retries and timeout
metaengine-openapi-go-nethttp api.yaml ./internal/api github.com/company/project client \
  --retries 3 \
  --timeout 30

# With custom headers
metaengine-openapi-go-nethttp api.yaml ./internal/api github.com/company/project client \
  --header "X-API-Version:API_VERSION_ENV"
```

---

## CLI Options

| Option | Description | Default |
|--------|-------------|---------|
| `--documentation` | Generate Go doc comments | `false` |
| `--options-threshold <n>` | Parameter count for options object | - |
| `--timeout <seconds>` | Default HTTP timeout in seconds | - |
| `--base-url-env <name>` | Env var name for base URL | - |
| `--bearer-auth <env-var>` | Read the bearer token from an environment variable | - |
| `--bearer-header <name>` | Custom bearer header name | `Authorization` |
| `--basic-auth <userEnv:passEnv>` | Read the basic auth credentials from environment variables | - |
| `--retries [n]` | Enable retries with optional max count | - |
| `--header <name:env-var>` | Custom header (repeatable) | - |
| `--include-tags <tags>` | Filter by OpenAPI tags (comma-separated) | - |
| `--strict-validation` | Enable strict OpenAPI validation | `false` |
| `--clean` | Clean output directory | `false` |
| `--verbose` | Enable verbose logging | `false` |
| `--help, -h` | Show help message | - |

---

## Generated Code Structure

```
output/
  ├── models/                    # One file per model
  │   ├── user.go               # type User struct { ... }
  │   ├── product.go
  │   └── ...
  ├── services/                  # One file per service/tag
  │   ├── users_service.go      # UsersService with all user operations
  │   ├── products_service.go
  │   └── ...
  └── types.go                   # Shared type aliases and enums
```

---

## Support

- **Issues**: [GitHub Issues](https://github.com/meta-engine/openapi-go-nethttp/issues)
- **Email**: info@metaengine.eu
- **Website**: [metaengine.eu](https://www.metaengine.eu)

---

## License

MIT License - see [LICENSE](./LICENSE) file for details.

---

## About This Repository

This is the **documentation and issue tracking repository** for MetaEngine OpenAPI Go net/http. [Go distribution](https://github.com/meta-engine/metaengine-openapi-go-nethttp/releases)

Source code is proprietary, but the package is free to use under MIT license.
