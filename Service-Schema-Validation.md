# Service Schema Validation

This document outlines the design and implementation for service-specific schema validation in AureaCore, expanding on the existing Schema Module to handle service configuration validation.

## Overview

Service Schema Validation ensures that service configurations adhere to defined schema requirements, providing consistent validation across the system and preventing configuration errors before they cause service issues.

## Design Goals

1. **Type Safety**: Provide type-safe representations of service configurations
2. **Flexible Validation**: Support various service types with extensible schemas
3. **Compatibility Checking**: Verify schema version compatibility for service configurations
4. **Dependency Validation**: Ensure service dependencies are correctly specified
5. **Error Reporting**: Provide detailed error messages for validation failures

## Component Diagram

```mermaid
graph TD
    subgraph "Schema Module"
        SM[SchemaManager]
        RS[RootSchema]
        SS[ServiceSchema]
        VS[ValidationService]
    end
    
    subgraph "Service Registry"
        SR[ServiceRegistry]
        SV[Service]
        SC[ServiceConfig]
    end
    
    SM -->|manages| RS
    SM -->|manages| SS
    SV -->|uses| VS
    SR -->|uses| SM
    SV -->|validated by| VS
    SV -->|contains| SC
    SC -->|conforms to| SS
```

## Class Diagram

```mermaid
classDiagram
    class ServiceSchema {
        +String name
        +String version
        +Option~String~ description
        +Option~String~ owner
        +ServiceType service_type
        +Vec~Endpoint~ endpoints
        +Option~Vec~Dependency~~ dependencies
    }
    
    class ServiceType {
        <<enumeration>>
        Rest
        Grpc
        GraphQL
        EventDriven
        Other(String)
    }
    
    class Endpoint {
        +String name
        +String path
        +Option~String~ method
        +Option~String~ description
    }
    
    class Dependency {
        +String service
        +Option~String~ version_constraint
        +bool required
    }
    
    class ValidationService {
        +validate_service(ServiceConfig) Result~()~
        +compile_schema(SchemaType) Result~Validator~
        +check_version_compatibility(String, String) VersionCompatibility
    }
    
    class SchemaType {
        <<enumeration>>
        Root
        Service
        Custom(String)
    }
    
    class VersionCompatibility {
        <<enumeration>>
        Compatible
        MinorIncompatible
        MajorIncompatible
    }
    
    class Service {
        +String name
        +ServiceConfig config
        +ServiceStatus status
        +DateTime last_updated
        +validate() Result~()~
        +update_config(ServiceConfig) Result~()~
    }
    
    ServiceSchema *-- ServiceType
    ServiceSchema *-- Endpoint
    ServiceSchema *-- Dependency
    ValidationService -- ServiceSchema : validates
    Service --> ValidationService : uses
```

## Sequence Diagram: Validation Flow

```mermaid
sequenceDiagram
    participant SR as ServiceRegistry
    participant SV as Service
    participant VS as ValidationService
    participant SM as SchemaManager
    
    SR->>SV: validate()
    SV->>VS: validate_service(config)
    VS->>SM: get_schema(SchemaType.Service)
    SM-->>VS: schema
    VS->>VS: compile_validator(schema)
    VS->>VS: validate_against_schema(config)
    
    alt Validation Successful
        VS-->>SV: Ok(())
        SV->>SV: set_status(Active)
        SV-->>SR: Ok(())
    else Validation Failed
        VS-->>SV: Err(ValidationError)
        SV->>SV: set_status(Error, message)
        SV-->>SR: Err(ValidationError)
    end
```

## Sequence Diagram: Version Compatibility Check

```mermaid
sequenceDiagram
    participant SV as Service
    participant VS as ValidationService
    
    SV->>VS: validate_service(config)
    VS->>VS: extract_versions(config)
    VS->>VS: check_version_compatibility(config_version, schema_version)
    
    alt Compatible
        VS->>VS: continue_validation()
    else Minor Incompatibility
        VS->>VS: log_warning()
        VS->>VS: continue_validation()
    else Major Incompatibility
        VS-->>SV: Err(IncompatibleVersion)
    end
```

## Code Structure

### Service Schema Definition

The `ServiceSchema` struct will provide a JSON Schema compatible model for validating service configurations:

```rust
use schemars::JsonSchema;
use serde::{Deserialize, Serialize};

/// Schema for a service configuration
#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
pub struct ServiceSchema {
    /// Name of the service
    pub name: String,
    /// Version of the service
    pub version: String,
    /// Description of the service
    pub description: Option<String>,
    /// Owner of the service
    pub owner: Option<String>,
    /// Service type
    pub service_type: ServiceType,
    /// Service endpoints
    pub endpoints: Vec<Endpoint>,
    /// Dependencies on other services
    pub dependencies: Option<Vec<Dependency>>,
}

// Additional supporting types...
```

### Validation Service

The `ValidationService` will handle schema compilation and validation:

```rust
pub struct ValidationService {
    schema_cache: HashMap<SchemaType, CompiledSchema>,
}

impl ValidationService {
    /// Validates a service configuration against its schema
    pub fn validate_service(&mut self, config: &ServiceConfig) -> Result<()> {
        let schema = self.get_or_compile_schema(SchemaType::Service)?;
        
        // Perform validation
        if let Err(errors) = schema.validate(config) {
            return Err(Error::ValidationError(format!("{:?}", errors)));
        }
        
        // Check version compatibility
        let compat = self.check_version_compatibility(
            config.schema_version.as_str(),
            CURRENT_SCHEMA_VERSION
        );
        
        match compat {
            VersionCompatibility::Compatible => Ok(()),
            VersionCompatibility::MinorIncompatible => {
                // Log warning but continue
                tracing::warn!("Minor schema version incompatibility");
                Ok(())
            },
            VersionCompatibility::MajorIncompatible => {
                Err(Error::IncompatibleVersion(format!(
                    "Schema version {} is incompatible with current version {}",
                    config.schema_version, CURRENT_SCHEMA_VERSION
                )))
            }
        }
    }
    
    // Additional methods...
}
```

### Integration with Service Module

The `Service` struct will integrate with the validation service:

```rust
impl Service {
    // Existing methods...

    /// Validates the service configuration
    pub fn validate(&mut self) -> Result<()> {
        self.status = ServiceStatus::new(ServiceState::Validating);
        
        // Get validator
        let mut validation_service = ValidationService::new();
        
        match validation_service.validate_service(&self.config) {
            Ok(_) => {
                self.status = ServiceStatus::new(ServiceState::Active);
                Ok(())
            },
            Err(err) => {
                let error_msg = format!("Validation failed: {}", err);
                self.set_error(error_msg);
                Err(err)
            }
        }
    }
}
```

## Error Handling

Validation errors will be categorized to provide clear feedback:

1. **Schema Validation Errors**: Failure to comply with JSON schema
2. **Version Compatibility Errors**: Incompatible schema versions
3. **Dependency Errors**: Invalid or unresolvable dependencies
4. **Resource Errors**: File access or parser errors

```rust
#[derive(Debug)]
pub enum Error {
    // Existing error types...
    ValidationError(String),
    IncompatibleVersion(String),
    DependencyError(String),
    // Additional error types...
}
```

## Implementation Plan

1. **Define Service Schema** (src/schema/service.rs)
   - Implement ServiceSchema struct and related types
   - Add JsonSchema derivation for validation

2. **Create ValidationService** (src/schema/validation.rs)
   - Implement schema compilation and caching
   - Add version compatibility checking
   - Create validation methods for different schema types

3. **Update Service Implementation** (src/registry/service.rs)
   - Enhance the validate() method to use ValidationService
   - Add schema version checking
   - Improve error reporting

4. **Integrate with ServiceRegistry** (src/registry/mod.rs)
   - Update service registration and update flows
   - Add validation for all services when configs change
   - Integrate with configuration storage

5. **Add Comprehensive Tests**
   - Unit tests for schema validation
   - Integration tests with sample configurations
   - Edge case and error handling tests

## Further Considerations

1. **Schema Evolution**: How will schema changes be managed over time?
2. **Custom Validators**: Support for validation beyond JSON Schema
3. **Schema Documentation**: Auto-generating documentation from schemas
4. **Validation Performance**: Optimization for large service catalogs

## Related Design Documents

- [Schema Module](Schema-Module) - Base schema system
- [Service Registry](Service-Registry) - Service management

## Status

This design is currently **Proposed** and awaiting implementation. 