# Architecture Decision Records (ADRs)

Architecture Decision Records (ADRs) document significant architectural decisions made during the development of AureaCore. Each ADR describes the context, decision, and consequences of an architectural choice.

## ADR List

| ID | Title | Status | Date |
|----|-------|--------|------|
| [ADR-0000](ADR-0000-Record-Architecture-Decisions) | Record Architecture Decisions | Accepted | 2024-03-29 |
| [ADR-0001](ADR-0001-Initial-Architecture) | Initial Architecture | Accepted | 2024-03-29 |
| [ADR-0002](ADR-0002-Backend-Language-Choice) | Backend Language Choice | Accepted | 2024-03-29 |
| [ADR-0003](ADR-0003-CAP-Considerations) | CAP Considerations | Accepted | 2024-03-29 |
| [ADR-0004](ADR-0004-Framework-Selection) | Framework Selection | Accepted | 2024-03-29 |

## ADR Process

### Creating a New ADR

1. Copy the template from the repository's `docs/adr/template.md`
2. Number it appropriately (next available number)
3. Fill in the relevant sections
4. Submit a PR for review

### ADR Format

Each ADR should include:

- **Title**: A descriptive title in the format "ADR-NNNN: Title"
- **Status**: One of: Proposed, Accepted, Rejected, Superseded, Amended
- **Context**: Background information and problem statement
- **Decision**: The decision made and rationale
- **Consequences**: Impact and trade-offs of the decision
- **References**: Related resources or ADRs

### Updating ADRs

ADRs are not meant to be updated once accepted, but they can be superseded by newer ADRs. If a decision has changed:

1. Create a new ADR that supersedes the old one
2. Update the status of the old ADR to "Superseded by ADR-XXXX"
3. Reference the old ADR in the new one
