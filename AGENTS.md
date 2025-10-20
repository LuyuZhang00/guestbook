# AGENTS.md

This file provides guidance to Qoder (qoder.com) when working with code in this repository.

## Project Overview

This is a Kubernetes controller built with Kubebuilder. It follows the standard Kubernetes operator pattern for managing custom resources in a Kubernetes cluster.

## Common Commands

### Development Workflow
- `make help` - Display all available make targets
- `make build` - Build the manager binary
- `make run` - Run the controller locally
- `make fmt` - Format Go code
- `make vet` - Vet Go code for issues
- `make generate` - Generate code (DeepCopy methods)
- `make manifests` - Generate CRDs, RBAC, and webhook manifests

### Testing
- `make test` - Run unit tests
- `make test-e2e` - Run end-to-end tests (requires Kind)
- `make setup-test-e2e` - Set up Kind cluster for e2e tests

### Linting
- `make lint` - Run golangci-lint
- `make lint-fix` - Run golangci-lint with auto-fix
- `make lint-config` - Verify linter configuration

### Building and Deployment
- `make docker-build` - Build Docker image
- `make docker-push` - Push Docker image
- `make docker-buildx` - Build multi-architecture Docker images
- `make install` - Install CRDs into cluster
- `make uninstall` - Uninstall CRDs from cluster
- `make deploy` - Deploy controller to cluster
- `make undeploy` - Undeploy controller from cluster
- `make build-installer` - Generate consolidated YAML installer

### Running a Single Test
To run a specific test, use:
```bash
go test -v ./path/to/package -run TestName
```

## Code Architecture

### Project Structure
- `cmd/` - Main application entry point
- `config/` - Kubernetes manifests and Kustomize configurations
- `test/` - Test files including e2e tests
- `hack/` - Helper scripts
- `docs/` - Documentation files

### Key Components
1. **Main Controller** - Entry point in `cmd/main.go` sets up the manager and initializes the scheme
2. **Custom Resources** - Defined in the `api/` directory (not present in current structure but would be added)
3. **Controllers** - Implement the reconciliation logic (not present in current structure but would be added)
4. **Webhooks** - Validation and mutation webhooks (not present in current structure but would be added)

### Kubernetes Integration
- Uses `controller-runtime` library for building Kubernetes controllers
- Follows operator pattern with reconcilers
- Integrates with Kubernetes API through `client-go`
- Uses Kustomize for configuration management

### Configuration Management
- Kustomize-based configuration in `config/` directory
- Separate configurations for:
  - Default deployment (`config/default/`)
  - Manager settings (`config/manager/`)
  - Network policies (`config/network-policy/`)
  - Prometheus monitoring (`config/prometheus/`)
  - RBAC permissions (`config/rbac/`)