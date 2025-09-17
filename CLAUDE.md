I've analyzed the registration-operator codebase and created a comprehensive CLAUDE.md file. Here's what I found:

## Key Findings:

**Important**: This repository is deprecated - the code has been moved to the main [ocm repository](https://github.com/open-cluster-management-io/ocm).

## Architecture Summary:

This is a Kubernetes operator that manages two main components:

1. **Cluster Manager** (Hub side) - Installs OCM foundation on hub clusters
2. **Klusterlet** (Managed cluster side) - Installs agent components on managed clusters

## Development Commands:
- `make build` - Build the operator
- `make verify` - Run linting, security checks, CRD validation  
- `make test` - Unit tests
- `make test-integration` - Integration tests
- `make test-e2e` - End-to-end tests
- `make deploy` - Deploy both hub and spoke components
- `make images` - Build container images

The CLAUDE.md file includes detailed information about the architecture, deployment modes (Default, Hosted, All-in-one), key packages, environment variables, and testing requirements that will help future Claude Code instances work effectively with this codebase.
