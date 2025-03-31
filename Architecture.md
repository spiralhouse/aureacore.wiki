# AureaCore Architecture

AureaCore is designed with a modular architecture that emphasizes separation of concerns, testability, and extensibility.

## Core Components

1. **Service Registry** - Manages service definitions and their lifecycle
2. **Schema Module** - Validates configuration structures
3. **Git Provider** - Handles GitOps-based configuration management
4. **Config Store** - Manages local file storage of configurations
5. **API Layer** - Exposes functionality through REST and GraphQL APIs
6. **UI** - Provides a modern web interface for service management

## System Diagram

```mermaid
graph TD
    A[User/Client] --> B[UI]
    A --> C[API]
    B --> C
    C --> D[Service Registry]
    D --> E[Schema Module]
    D --> F[Git Provider]
    D --> G[Config Store]
    F --> H[(Git Repository)]
    G --> I[(Local Files)]
```

## Data Flow

1. Configuration changes are committed to a Git repository
2. Git Provider detects changes and syncs them to the local file system
3. Service Registry loads configurations through the Config Store
4. Schema Module validates all configurations
5. Service Registry updates its in-memory state
6. API Layer exposes the updated service information
7. UI reflects the changes

## Design Principles

- **GitOps-first:** All configuration changes are version-controlled
- **Schema validation:** Strong typing and validation for all configurations
- **Modular design:** Components are loosely coupled for independent evolution
- **Test-driven development:** High test coverage for all components
- **API-first:** All functionality is exposed through well-defined APIs

## See Also

- [Service Registry](Service-Registry) - Detailed design of the service registry
- [Schema Module](Schema-Module) - Schema validation system
- [Architecture Decision Records](Architecture-Decision-Records) - Key architectural decisions
