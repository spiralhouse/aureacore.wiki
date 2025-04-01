# Dependency Management

This document outlines the design and implementation for service dependency management in AureaCore, enabling tracking, validation, and analysis of relationships between services.

## Overview

Dependency Management tracks relationships between services in the registry, allowing for dependency validation, circular dependency detection, and dependency-aware operations. This feature is critical for understanding the impact of changes, ensuring system stability, and managing service lifecycles.

## Design Goals

1. **Dependency Tracking**: Track explicit dependencies between services
2. **Dependency Validation**: Verify that referenced services exist and are compatible
3. **Circular Dependency Detection**: Identify and report circular dependencies
4. **Version Compatibility**: Check version constraints between dependent services
5. **Dependency Resolution**: Determine the correct order for operations on dependent services
6. **Impact Analysis**: Analyze the impact of service changes on dependent services

## Component Diagram

```mermaid
graph TD
    subgraph "Dependency Management"
        DM[DependencyManager]
        DG[DependencyGraph]
        DR[DependencyResolver]
    end
    
    subgraph "Service Registry"
        SR[ServiceRegistry]
        SV[Service]
        SC[ServiceConfig]
    end
    
    subgraph "Schema Module"
        VS[ValidationService]
    end
    
    DM -->|manages| DG
    DM -->|uses| DR
    SR -->|uses| DM
    SV -->|contains| SC
    SC -->|references| DM
    DM -->|validates with| VS
```

## Class Diagram

```mermaid
classDiagram
    class Dependency {
        +String service_name
        +Option~String~ version_constraint
        +bool required
    }
    
    class DependencyManager {
        +build_dependency_graph(services) DependencyGraph
        +validate_dependencies(service) Result~ValidationSummary~
        +resolve_dependencies(services) Vec~String~
        +get_dependent_services(service_name) Vec~Service~
        +check_circular_dependencies(service_name) Result~Option~CycleInfo~~
        +check_version_compatibility(service, dependency) VersionCompatibility
    }
    
    class DependencyGraph {
        -HashMap~String, Vec~Edge~~ adjacency_list
        +add_edge(from, to, metadata) void
        +get_neighbors(node) Vec~String~
        +detect_cycles() Option~CycleInfo~
        +topological_sort() Result~Vec~String~~
        +get_subgraph(roots) DependencyGraph
    }
    
    class DependencyResolver {
        +resolve_order(graph) Result~Vec~String~~
        +detect_cycles(graph) Option~CycleInfo~
        +find_impact_path(graph, changed_service) Vec~String~
    }
    
    class CycleInfo {
        +Vec~String~ cycle_path
        +String description
    }
    
    class ServiceConfig {
        +String name
        +String version
        +Vec~Dependency~ dependencies
    }
    
    class ValidationSummary {
        +Vec~Service~ successful
        +HashMap~String, Vec~String~~ warnings
        +Vec~ServiceError~ failed
        +add_success(service) void
        +add_warning(service, message) void
        +add_failure(service, error) void
    }
    
    DependencyManager --> DependencyGraph : creates
    DependencyManager --> DependencyResolver : uses
    DependencyManager --> ValidationSummary : produces
    ServiceConfig --> Dependency : contains
    DependencyGraph ..> CycleInfo : returns
```

## Sequence Diagram: Dependency Validation

```mermaid
sequenceDiagram
    participant SR as ServiceRegistry
    participant DM as DependencyManager
    participant SV as Service
    participant VS as ValidationService
    
    SR->>DM: validate_dependencies(service)
    DM->>SV: get_dependencies()
    SV-->>DM: dependencies
    
    loop For Each Dependency
        DM->>SR: get_service(dependency.service_name)
        
        alt Service Exists
            SR-->>DM: Some(dependent_service)
            DM->>VS: check_version_compatibility(service, dependent_service)
            
            alt Compatible
                VS-->>DM: VersionCompatibility::Compatible
                DM->>DM: add_success(dependency)
            else Minor Incompatibility
                VS-->>DM: VersionCompatibility::MinorIncompatible
                DM->>DM: add_warning(dependency, "Minor version incompatibility")
            else Major Incompatibility
                VS-->>DM: VersionCompatibility::MajorIncompatible
                DM->>DM: add_failure(dependency, "Major version incompatibility")
            end
            
        else Service Not Found
            SR-->>DM: None
            
            alt Required Dependency
                DM->>DM: add_failure(dependency, "Required dependency not found")
            else Optional Dependency
                DM->>DM: add_warning(dependency, "Optional dependency not found")
            end
        end
    end
    
    DM-->>SR: validation_summary
```

## Sequence Diagram: Circular Dependency Detection

```mermaid
sequenceDiagram
    participant SR as ServiceRegistry
    participant DM as DependencyManager
    participant DG as DependencyGraph
    participant DR as DependencyResolver
    
    SR->>DM: build_dependency_graph()
    DM->>SR: get_all_services()
    SR-->>DM: services
    
    loop For Each Service
        DM->>DG: add_edges(service, dependencies)
    end
    
    DM->>DR: detect_cycles(graph)
    DR->>DR: run_cycle_detection_algorithm()
    
    alt No Cycles
        DR-->>DM: None
        DM-->>SR: Ok(())
    else Cycles Detected
        DR-->>DM: Some(CycleInfo)
        DM-->>SR: Err(CircularDependencyError)
    end
```

## Sequence Diagram: Dependency Resolution Order

```mermaid
sequenceDiagram
    participant SR as ServiceRegistry
    participant DM as DependencyManager
    participant DR as DependencyResolver
    
    SR->>DM: resolve_dependencies(services)
    DM->>DM: build_dependency_graph(services)
    DM->>DR: resolve_order(graph)
    
    alt Resolvable
        DR-->>DM: Ok(ordered_services)
        DM-->>SR: ordered_services
    else Unresolvable (Cycles)
        DR-->>DM: Err(CycleError)
        DM-->>SR: Err(CircularDependencyError)
    end
```

## Code Structure

### Dependency Model

```rust
use serde::{Deserialize, Serialize};

/// Represents a dependency on another service
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Dependency {
    /// Name of the service this depends on
    pub service_name: String,
    
    /// Version constraint (semver expression)
    pub version_constraint: Option<String>,
    
    /// Whether this dependency is required
    #[serde(default = "default_true")]
    pub required: bool,
}

fn default_true() -> bool {
    true
}
```

### Dependency Manager

```rust
pub struct DependencyManager {
    registry: Arc<RwLock<ServiceRegistry>>,
    validation_service: Arc<ValidationService>,
}

impl DependencyManager {
    pub fn new(registry: Arc<RwLock<ServiceRegistry>>, validation_service: Arc<ValidationService>) -> Self {
        Self {
            registry,
            validation_service,
        }
    }
    
    /// Builds a dependency graph from all services in the registry
    pub fn build_dependency_graph(&self) -> Result<DependencyGraph> {
        let registry = self.registry.read().unwrap();
        let services = registry.list_services();
        
        let mut graph = DependencyGraph::new();
        
        // Add all services as nodes first
        for service in &services {
            graph.add_node(service.name.clone());
        }
        
        // Add edges for dependencies
        for service in &services {
            if let Some(dependencies) = &service.config.dependencies {
                for dependency in dependencies {
                    graph.add_edge(
                        service.name.clone(),
                        dependency.service_name.clone(),
                        EdgeMetadata {
                            required: dependency.required,
                            version_constraint: dependency.version_constraint.clone(),
                        },
                    );
                }
            }
        }
        
        Ok(graph)
    }
    
    /// Validates all dependencies for a service
    pub fn validate_dependencies(&self, service_name: &str) -> Result<ValidationSummary> {
        let registry = self.registry.read().unwrap();
        let service = registry.get_service(service_name)?;
        
        let mut summary = ValidationSummary::new();
        
        if let Some(dependencies) = &service.config.dependencies {
            for dependency in dependencies {
                match registry.get_service(&dependency.service_name) {
                    Ok(dependent_service) => {
                        // Check version compatibility
                        if let Some(constraint) = &dependency.version_constraint {
                            match self.check_version_compatibility(constraint, &dependent_service.config.version) {
                                VersionCompatibility::Compatible => {
                                    summary.add_success(dependent_service.clone());
                                },
                                VersionCompatibility::MinorIncompatible => {
                                    summary.add_warning(
                                        dependent_service.name.clone(),
                                        format!(
                                            "Minor version incompatibility: required {} but found {}",
                                            constraint, dependent_service.config.version
                                        ),
                                    );
                                },
                                VersionCompatibility::MajorIncompatible => {
                                    summary.add_failure(
                                        dependent_service.name.clone(),
                                        AureaCoreError::Validation(format!(
                                            "Major version incompatibility: required {} but found {}",
                                            constraint, dependent_service.config.version
                                        )),
                                    );
                                },
                            }
                        } else {
                            summary.add_success(dependent_service.clone());
                        }
                    },
                    Err(_) => {
                        if dependency.required {
                            summary.add_failure(
                                dependency.service_name.clone(),
                                AureaCoreError::ServiceNotFound(dependency.service_name.clone()),
                            );
                        } else {
                            summary.add_warning(
                                service_name.to_string(),
                                format!("Optional dependency '{}' not found", dependency.service_name),
                            );
                        }
                    }
                }
            }
        }
        
        Ok(summary)
    }
    
    /// Checks for circular dependencies in the service graph
    pub fn check_circular_dependencies(&self) -> Result<Option<CycleInfo>> {
        let graph = self.build_dependency_graph()?;
        Ok(graph.detect_cycles())
    }
    
    /// Resolves dependencies in topological order
    pub fn resolve_dependencies(&self, service_names: &[String]) -> Result<Vec<String>> {
        let graph = self.build_dependency_graph()?;
        let resolver = DependencyResolver::new();
        resolver.resolve_order(&graph, service_names)
    }
    
    // Additional methods for dependency management
}
```

### Dependency Graph

```rust
type Node = String;

#[derive(Debug, Clone)]
pub struct EdgeMetadata {
    pub required: bool,
    pub version_constraint: Option<String>,
}

#[derive(Debug)]
pub struct DependencyGraph {
    adjacency_list: HashMap<Node, Vec<(Node, EdgeMetadata)>>,
}

impl DependencyGraph {
    pub fn new() -> Self {
        Self {
            adjacency_list: HashMap::new(),
        }
    }
    
    pub fn add_node(&mut self, node: Node) {
        self.adjacency_list.entry(node).or_insert_with(Vec::new);
    }
    
    pub fn add_edge(&mut self, from: Node, to: Node, metadata: EdgeMetadata) {
        // Ensure both nodes exist
        self.add_node(from.clone());
        self.add_node(to.clone());
        
        // Add directed edge
        if let Some(edges) = self.adjacency_list.get_mut(&from) {
            edges.push((to, metadata));
        }
    }
    
    pub fn get_neighbors(&self, node: &Node) -> Vec<&Node> {
        self.adjacency_list
            .get(node)
            .map(|edges| edges.iter().map(|(to, _)| to).collect())
            .unwrap_or_default()
    }
    
    pub fn detect_cycles(&self) -> Option<CycleInfo> {
        // Implementation of cycle detection algorithm (e.g., DFS with stack tracking)
        // This returns information about the first cycle found, if any
        
        // For each node, perform DFS and track visited nodes
        for start_node in self.adjacency_list.keys() {
            let mut visited = HashSet::new();
            let mut path = Vec::new();
            let mut path_set = HashSet::new();
            
            if self.dfs_detect_cycle(start_node, &mut visited, &mut path, &mut path_set) {
                // Extract the cycle from the path
                let cycle_start = path.iter().position(|n| n == path.last().unwrap()).unwrap();
                let cycle = path[cycle_start..].to_vec();
                
                return Some(CycleInfo {
                    cycle_path: cycle,
                    description: format!("Circular dependency detected: {}", cycle.join(" -> ")),
                });
            }
        }
        
        None
    }
    
    fn dfs_detect_cycle(
        &self,
        node: &Node,
        visited: &mut HashSet<Node>,
        path: &mut Vec<Node>,
        path_set: &mut HashSet<Node>,
    ) -> bool {
        // If the node is already in the current path, we found a cycle
        if path_set.contains(node) {
            path.push(node.clone());
            return true;
        }
        
        // If the node has been visited but is not in the current path, no cycle through this node
        if visited.contains(node) {
            return false;
        }
        
        // Mark as visited and add to current path
        visited.insert(node.clone());
        path.push(node.clone());
        path_set.insert(node.clone());
        
        // Check all neighbors
        for (neighbor, _) in self.adjacency_list.get(node).unwrap_or(&Vec::new()) {
            if self.dfs_detect_cycle(neighbor, visited, path, path_set) {
                return true;
            }
        }
        
        // Remove from current path when backtracking
        path.pop();
        path_set.remove(node);
        
        false
    }
    
    pub fn topological_sort(&self) -> Result<Vec<Node>, CycleInfo> {
        // Implementation of topological sort (e.g., Kahn's algorithm)
        // Returns ordered nodes or error if cycles exist
        
        // If there are cycles, topological sort is not possible
        if let Some(cycle_info) = self.detect_cycles() {
            return Err(cycle_info);
        }
        
        // Count incoming edges for each node
        let mut in_degree = HashMap::new();
        for node in self.adjacency_list.keys() {
            in_degree.insert(node.clone(), 0);
        }
        
        for (_, edges) in &self.adjacency_list {
            for (to, _) in edges {
                *in_degree.entry(to.clone()).or_insert(0) += 1;
            }
        }
        
        // Start with nodes that have no incoming edges
        let mut queue = VecDeque::new();
        for (node, degree) in &in_degree {
            if *degree == 0 {
                queue.push_back(node.clone());
            }
        }
        
        let mut sorted = Vec::new();
        
        // Process nodes in order
        while let Some(node) = queue.pop_front() {
            sorted.push(node.clone());
            
            // Reduce in-degree of neighbors
            if let Some(edges) = self.adjacency_list.get(&node) {
                for (to, _) in edges {
                    let degree = in_degree.get_mut(to).unwrap();
                    *degree -= 1;
                    if *degree == 0 {
                        queue.push_back(to.clone());
                    }
                }
            }
        }
        
        // Verify all nodes are included (redundant check since we already verified no cycles)
        if sorted.len() != self.adjacency_list.len() {
            // This should not happen given the cycle check above
            unreachable!("Topological sort failed despite no detected cycles");
        }
        
        Ok(sorted)
    }
}
```

### Dependency Resolver

```rust
pub struct DependencyResolver;

impl DependencyResolver {
    pub fn new() -> Self {
        Self
    }
    
    pub fn resolve_order(&self, graph: &DependencyGraph, service_names: &[String]) -> Result<Vec<String>> {
        // Create a subgraph containing only the requested services and their dependencies
        let subgraph = graph.get_subgraph(service_names);
        
        // Perform topological sort on the subgraph
        match subgraph.topological_sort() {
            Ok(ordered) => Ok(ordered),
            Err(cycle_info) => Err(AureaCoreError::CircularDependency(cycle_info.description)),
        }
    }
    
    /// Find services impacted by a change to the specified service
    pub fn find_impact_path(&self, graph: &DependencyGraph, service_name: &str) -> Vec<String> {
        // Implementation to find all services that depend on the specified service
        let mut impacted = Vec::new();
        let mut visited = HashSet::new();
        
        self.dfs_reverse_deps(graph, service_name, &mut visited, &mut impacted);
        
        impacted
    }
    
    fn dfs_reverse_deps(
        &self,
        graph: &DependencyGraph,
        node: &str,
        visited: &mut HashSet<String>,
        impacted: &mut Vec<String>,
    ) {
        if visited.contains(node) {
            return;
        }
        
        visited.insert(node.to_string());
        
        // Find all services that depend on this node
        for (from, edges) in &graph.adjacency_list {
            for (to, _) in edges {
                if to == node {
                    impacted.push(from.clone());
                    self.dfs_reverse_deps(graph, from, visited, impacted);
                }
            }
        }
    }
}
```

## Integration with Service Module

The Dependency Management system will integrate with the existing Service Registry and Validation systems:

1. The `ServiceRegistry` will be extended to use the `DependencyManager` for validation and operations
2. The `Service` validation process will include dependency validation
3. Service operations (update, delete) will consider dependency impacts

### Updates to ServiceRegistry

```rust
pub struct ServiceRegistry {
    services: HashMap<String, Service>,
    config_store: Arc<dyn ConfigStore>,
    validation_service: Arc<ValidationService>,
    dependency_manager: Arc<DependencyManager>,
}

impl ServiceRegistry {
    // Extend validate_all_services to include dependency validation
    pub fn validate_all_services(&mut self) -> ValidationSummary {
        let mut summary = ValidationSummary::new();
        
        // First validate individual services
        for service in self.services.values_mut() {
            match service.validate() {
                Ok(_) => {
                    summary.add_success(service.clone());
                }
                Err(e) => {
                    summary.add_failure(service.name.clone(), e);
                }
            }
        }
        
        // Then validate dependencies between services
        let services_to_validate: Vec<String> = self.services.keys().cloned().collect();
        for service_name in services_to_validate {
            match self.dependency_manager.validate_dependencies(&service_name) {
                Ok(dep_summary) => {
                    // Merge dependency validation results into main summary
                    summary.merge(dep_summary);
                }
                Err(e) => {
                    summary.add_failure(service_name, e);
                }
            }
        }
        
        // Check for circular dependencies
        if let Ok(Some(cycle_info)) = self.dependency_manager.check_circular_dependencies() {
            for service_name in &cycle_info.cycle_path {
                summary.add_warning(
                    service_name.clone(),
                    format!("Part of circular dependency: {}", cycle_info.description),
                );
            }
        }
        
        summary
    }
    
    // New method to get ordered services for operations
    pub fn get_ordered_services(&self, service_names: &[String]) -> Result<Vec<String>> {
        self.dependency_manager.resolve_dependencies(service_names)
    }
    
    // New method to analyze impact of changing a service
    pub fn analyze_impact(&self, service_name: &str) -> Result<Vec<String>> {
        let graph = self.dependency_manager.build_dependency_graph()?;
        let resolver = DependencyResolver::new();
        Ok(resolver.find_impact_path(&graph, service_name))
    }
}
```

## Testing Strategy

### Unit Tests

1. **Dependency Model Tests**
   - Test serialization and deserialization of dependencies
   - Test version constraint parsing

2. **Dependency Graph Tests**
   - Test graph construction
   - Test cycle detection with various graph configurations
   - Test topological sorting with acyclic graphs
   - Test subgraph extraction

3. **Dependency Manager Tests**
   - Test dependency validation with mock services
   - Test version compatibility checking
   - Test dependency resolution

### Integration Tests

1. **Dependency Validation Flow Tests**
   - Test end-to-end validation of dependencies
   - Test validation with missing dependencies
   - Test validation with version incompatibilities

2. **Circular Dependency Tests**
   - Test detection of simple circular dependencies
   - Test detection of complex circular dependencies
   - Test behavior when circular dependencies are present

3. **Dependency Resolution Tests**
   - Test correct ordering of operations based on dependencies
   - Test impact analysis of service changes

## Implementation Plan

1. **Phase 1: Core Dependency Model**
   - Implement Dependency struct
   - Update ServiceConfig to include dependencies
   - Implement basic validation in Service.validate()

2. **Phase 2: Dependency Graph**
   - Implement DependencyGraph
   - Implement cycle detection algorithm
   - Implement topological sorting

3. **Phase 3: Dependency Manager**
   - Implement DependencyManager
   - Integrate with ServiceRegistry
   - Implement dependency validation

4. **Phase 4: Advanced Features**
   - Implement impact analysis
   - Implement dependency-aware operations
   - Add visualization capabilities (future enhancement)

## Rollout Strategy

1. Implement as a feature flag that can be enabled/disabled
2. Add comprehensive logging for dependency validation
3. Start with non-blocking warnings for dependency issues
4. Gradually increase strictness as dependency data quality improves

## Future Enhancements

1. **Visualization**: Generate dependency graphs for visualization
2. **Metrics**: Track dependency health and stability metrics
3. **API**: Expose dependency information through API endpoints
4. **UI Integration**: Show dependency information in UI
5. **Impact Prediction**: Predict impact of proposed changes 