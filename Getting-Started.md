# Getting Started with AureaCore

This guide will help you get AureaCore up and running for development or exploration.

## Prerequisites

* Rust 1.75 or later
* MongoDB 7.0 or later (optional, for certain features)
* Node.js 20.0 or later (for UI development)
* Git

## Development Environment Options

AureaCore supports two development workflows:

### Option 1: Dev Container (Recommended)

The easiest way to get started is using [Dev Containers](https://containers.dev/). This approach provides a consistent, pre-configured development environment with all required tools and dependencies.

Requirements:
- [Docker](https://www.docker.com/get-started)
- [VS Code](https://code.visualstudio.com/) with the [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

To start developing:
1. Clone the repository
   ```bash
   git clone https://github.com/spiralhouse/aureacore.git
   cd aureacore
   ```
2. Open in VS Code
   ```bash
   code .
   ```
3. When prompted "Reopen in Container", click "Yes"
   - Or press `F1`, type "Dev Containers: Reopen in Container"

The container includes:
- Rust nightly toolchain with required components
- All development tools (cargo-deny, grcov, etc.)
- Redis server
- Task runner
- Recommended VS Code extensions
- Git and GitHub CLI configuration

### Option 2: Local Setup

If you prefer a local setup, you'll need to install the required tools manually:

1. Clone the repository
   ```bash
   git clone https://github.com/spiralhouse/aureacore.git
   cd aureacore
   ```

2. Install Task:
   ```bash
   # macOS
   brew install go-task

   # Linux
   sh -c "$(curl --location https://taskfile.dev/install.sh)" -- -d -b ~/.local/bin

   # Windows (with scoop)
   scoop install task
   ```

3. Install development tools:
   ```bash
   task setup
   ```

## Development Commands

AureaCore provides several task commands for common development activities:

```bash
task                 # Show all available tasks
task format          # Check code formatting
task format-fix      # Fix code formatting
task lint           # Run clippy lints
task test           # Run tests
task coverage       # Generate code coverage report
task deps           # Check dependencies and licenses
task audit          # Run security audit
task check-all      # Run all checks
```

## Project Structure

```
aureacore/
├── .devcontainer/    # Dev container configuration
├── .github/          # GitHub workflows and templates
├── src/              # Source code
│   ├── registry/     # Service registry implementation
│   ├── schema/       # Schema validation module
│   └── ...           # Other modules
├── tests/            # Integration tests
├── docs/             # Documentation
└── README.md         # Project overview
```

## Running Tests

AureaCore follows test-driven development practices. To run all tests:

```bash
cargo test
```

Or using the task runner:

```bash
task test
```

## Next Steps

- Explore the [Architecture](Architecture) to understand the system design
- Read about the [Service Registry](Service-Registry) to understand core functionality
- Check out the [Architecture Decision Records](Architecture-Decision-Records) for design rationales
