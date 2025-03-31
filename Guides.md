# AureaCore Guides

This section contains how-to guides for common tasks with AureaCore.

## Configuration Management

### Root Configuration

The root configuration file is the entry point for AureaCore. It defines global settings and lists all services managed by the system.

Example root configuration:

```yaml
version: "1.0"
global:
  config_dir: "/etc/aureacore/configs"
  default_namespace: "default"
services:
  - name: "auth-service"
    config_path: "auth/config.yaml"
    namespace: "auth"
  - name: "api-gateway"
    config_path: "gateway/config.yaml"
  - name: "user-service"
    config_path: "users/config.yaml"
    namespace: "users"
```

### Service Configuration

Each service has its own configuration file. The structure depends on the service type, but all service configurations include a schema version.

Example service configuration:

```yaml
version: "1.0"
name: "auth-service"
description: "Authentication and authorization service"
repository: "https://github.com/example/auth-service"
owner: "auth-team"
contacts:
  - type: "slack"
    value: "#auth-team"
  - type: "email"
    value: "auth-team@example.com"
dependencies:
  - service: "user-service"
    type: "runtime"
  - service: "database"
    type: "infrastructure"
```

## Git Integration

AureaCore uses Git for configuration storage and versioning. To set up Git integration:

1. Create a Git repository for your configurations
2. Initialize AureaCore with the repository URL and branch
3. Push your initial configurations to the repository

Example initialization:

```rust
let registry = ServiceRegistry::new(
    "https://github.com/example/aureacore-config.git",
    "main",
    PathBuf::from("/var/lib/aureacore/config")
)?;
registry.init()?;
```

## Common Tasks

### Adding a New Service

To add a new service to AureaCore:

1. Create a service configuration file in the appropriate directory
2. Add a reference to the service in the root configuration
3. Commit and push the changes to the Git repository
4. AureaCore will detect the changes and register the new service

### Updating Service Configuration

To update an existing service:

1. Modify the service configuration file
2. Commit and push the changes to the Git repository
3. AureaCore will detect the changes and update the service

## Additional Guides

More detailed guides will be added as AureaCore development progresses.
