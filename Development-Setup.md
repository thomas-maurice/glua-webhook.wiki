# Development Setup

Guide for developing and contributing to glua-webhook.

## Prerequisites

- Go 1.25+
- kubectl
- kind (for local K8s testing)
- make
- git

## Quick Setup with Nix (Recommended)

glua-webhook provides a Nix flake with all dependencies:

```bash
# Clone repository
git clone https://github.com/thomas-maurice/glua-webhook
cd glua-webhook

# Enable direnv (automatically loads Nix environment)
direnv allow

# Or manually enter Nix shell
nix develop
```

The flake provides: Go, kubectl, kind, make, golangci-lint, curl, wget

## Manual Setup

Install dependencies manually:

```bash
# Install Go 1.25+
# Install kubectl: https://kubernetes.io/docs/tasks/tools/
# Install kind: https://kind.sigs.k8s.io/docs/user/quick-start/
# Install make (usually pre-installed)
```

## Build and Test

```bash
# Build binaries
make build

# Run all tests (unit + integration)
make

# Run only unit tests
make test-unit

# Run integration test with Kind cluster
make test-k8sclient

# Format code
go fmt ./...

# Lint (optional)
make lint
```

## Local Testing with Kind

```bash
# Create Kind cluster
make kind-create

# Build and deploy to Kind
make kind-deploy

# Watch logs
kubectl logs -n glua-webhook deployment/glua-webhook -f

# Test changes
kubectl apply -f examples/manifests/07-example-pod.yaml

# Clean up
make kind-delete
```

## Project Structure

```
.
├── cmd/glua-webhook/      # CLI commands
│   ├── main.go            # Entrypoint
│   ├── root.go            # Root command
│   ├── exec.go            # Local testing command
│   └── webhook.go         # Webhook server command
├── pkg/
│   ├── luarunner/         # Lua execution engine
│   ├── scriptloader/      # ConfigMap loader
│   └── webhook/           # HTTP handlers
├── examples/
│   ├── manifests/         # Kubernetes YAMLs
│   └── scripts/           # Example Lua scripts
├── Makefile               # Build targets
├── flake.nix              # Nix development environment
└── .envrc                 # direnv configuration
```

## Contributing Workflow

1. Fork the repository
2. Create feature branch: `git checkout -b feature/my-feature`
3. Write code and tests (>70% coverage required)
4. Run `make` to verify tests pass
5. Run `go fmt ./...` to format code
6. Update documentation (README.md, wiki)
7. Submit pull request

## See Also

- [Quick Start](Quick-Start)
- [Contributing](Contributing)
- [Architecture](Architecture)
