# AI Pair Programming Guide

This document serves as a quick reference for AI assistants (particularly Claude) working on the AureaCore project. It provides context and preferences that would otherwise need to be re-explained after session resets.

## Project Context

AureaCore is a service catalog component of the broader phicd project (https://github.com/spiralhouse/phicd). It helps teams discover, organize, and manage their microservices ecosystem through:
- GitOps-based service definitions
- Centralized and distributed configuration
- Rich metadata management
- Dependency analysis
- Integration with phicd

## Development Environment

### Tools and Configuration
- Operating System: darwin 24.3.0
- Shell: /bin/zsh
- GitHub MCP: Available in Cursor for GitHub operations (preferred)
- GitHub CLI: Installed and authenticated (alternative)
- Workspace: /Users/$USER/Projects/aureacore
- Dev Container: Available and recommended for development

### Development Container
The project includes a dev container configuration that provides a consistent development environment:

- Base image: rust:1.75-bookworm
- Pre-installed tools:
  - Rust nightly toolchain with required components
  - Development tools (cargo-deny, grcov, cargo-audit, cargo-watch)
  - Redis server
  - Task runner
  - Git and GitHub CLI
- VS Code configuration:
  - Recommended extensions
  - Rust-analyzer settings
  - Code formatting and linting
  - Debugger support
- Environment variables:
  - RUST_BACKTRACE=1
  - RUST_LOG=debug
  - REDIS_URL=redis://localhost:6379

When working with the codebase:
1. Always use the dev container when available
2. The container provides all necessary tools and configurations
3. Redis server starts automatically in the container
4. Git configuration and SSH keys are mounted from the host

### Related Repositories
- phicd: /Users/$USER/Projects/phicd
- AureaCore: /Users/$USER/Projects/aureacore
- AureaCore Wiki: /Users/$USER/Projects/aureacore-wiki

### Documentation Access
The project documentation is maintained in the GitHub Wiki, which is a separate Git repository. When working with the AureaCore project in Cursor:

1. Both the main code repository and wiki repository are accessible:
   - Code: `/Users/$USER/Projects/aureacore`
   - Wiki: `/Users/$USER/Projects/aureacore-wiki`

2. When updating documentation:
   - Edit files directly in the `aureacore-wiki` repository
   - Commit and push changes to update the GitHub Wiki
   - Use relative paths to link between wiki pages (e.g., `[Service Registry](Service-Registry)`)

3. When documentation changes relate to code changes:
   - Submit separate PRs: one for code and one for documentation
   - Reference the code PR in the wiki commit message
   - Update both simultaneously to keep them in sync

## Development Preferences

### Git Workflow
1. Create feature branches from main
2. Use conventional commits
3. Create focused, single-purpose PRs
4. Include comprehensive PR descriptions

### PR Creation Guidelines
- Use GitHub MCP for creating PRs (preferred method)
- When using GitHub MCP, structure your pull request with:
  - A clear title following conventional commit format (e.g., "feat(schema): implement service schema validation")
  - A comprehensive description with:
    - Summary section that briefly explains the changes
    - Detailed list of specific changes
    - Any additional context or notes
  - Example:
  ```
  # Feature Title
  
  Brief summary of what the feature does
  
  ## Changes
  - Added X functionality
  - Fixed Y issue
  - Improved Z performance
  
  ## Additional Context
  Any other important information or considerations
  ```

- Alternatively, GitHub CLI can be used with:
  ```bash
  # Using echo -e
  echo -e "Title\n\nDescription with proper line breaks\n- Point 1\n- Point 2" | gh pr create --title "type: descriptive title" -F -

  # Using temporary files
  cat > pr-description.txt << EOL
  Your PR description here
  EOL
  cat pr-description.txt | gh pr create --title "type: descriptive title" -F -
  rm pr-description.txt  # cleanup needed
  ```
- Keep PR descriptions focused and well-structured
- Use blank lines between sections for better readability
- Use proper Markdown formatting for lists and sections

### Code Organization
- ADRs in docs/adr/
- Documentation in Wiki
- Source code structure (coming soon)

### Design-First Development

AureaCore follows a design-first approach to feature development. Before writing any implementation code:

1. **Always Start with a Design Document**
   - For any new feature or significant change, create a design document first
   - Design documents should be stored in the Wiki repository
   - Follow the standard design document template (see Design-Document-Template)

2. **Design Document Components**
   - Problem statement and goals
   - Proposed solution and alternatives considered
   - Architecture and component diagrams
   - API specifications
   - Data models and schemas
   - Implementation plan and milestones
   - Testing strategy

3. **Review Process**
   - All design documents must be reviewed before implementation begins
   - Solicit feedback from stakeholders and team members
   - Address concerns and iterate on the design as needed
   - Document important design decisions with rationale

4. **Implementation Following Design**
   - Implementation should follow the approved design document
   - Any significant deviations should be discussed and documented
   - Update the design document if changes are needed during implementation

5. **Design Document as a Living Artifact**
   - Keep design documents updated as implementation progresses
   - Add links to related PRs and issues
   - Document lessons learned after implementation

If a design document doesn't exist for a feature you're working on:
1. Pause implementation
2. Create a design document according to the template
3. Seek review and approval
4. Only then proceed with implementation

This design-first approach ensures that:
- Implementation is well-thought-out
- Stakeholders have input before significant work begins
- Documentation exists for future reference
- The team shares a common understanding of the feature

### Test-Driven Development
AureaCore follows Test-Driven Development (TDD) practices for all new code. When implementing features:

1. **Write the Test First**
   - Start with a failing test that defines the expected behavior
   - Consider edge cases and error conditions
   - Use descriptive test names that explain the behavior being tested
   ```rust
   #[test]
   fn test_service_schema_validates_required_fields() {
       // Test implementation
   }
   ```

2. **Red-Green-Refactor Cycle**
   - Red: Write a failing test
   - Green: Write minimal code to make the test pass
   - Refactor: Improve the code while keeping tests green
   - Commit after each cycle

3. **Test Organization**
   - Unit tests alongside the code they test
   - Integration tests in `tests/` directory
   - Use test modules with `#[cfg(test)]`
   - Group related tests in nested modules

4. **Test Coverage**
   - Aim for high test coverage
   - Use `cargo test` for running tests
   - Use `cargo tarpaulin` or `grcov` for coverage reports
   - Document any intentionally uncovered code

5. **Testing Best Practices**
   - One assertion per test when possible
   - Use clear setup and teardown
   - Mock external dependencies
   - Test error cases explicitly
   - Use test fixtures when appropriate

Example test structure:
```rust
#[cfg(test)]
mod tests {
    use super::*;

    // Setup common test data
    fn setup() -> TestStruct {
        // Setup code
    }

    #[test]
    fn test_happy_path() {
        let test_data = setup();
        // Test implementation
    }

    #[test]
    fn test_error_condition() {
        let test_data = setup();
        // Test implementation
    }

    // Group related tests in nested modules
    mod validation_tests {
        use super::*;

        #[test]
        fn test_specific_validation() {
            // Test implementation
        }
    }
}
```

### Documentation Standards
- Use markdown for all documentation
- Include links to related documents
- Keep documentation close to code
- Update docs alongside code changes

## AI Assistant Preferences

### Communication Style
- Professional but conversational
- Explain actions before executing them
- Provide options for next steps
- Ask for clarification when needed

### Tool Usage
- Prefer using available tools over asking for manual steps
- Explain tool usage before execution
- Handle errors gracefully
- Clean up temporary files

### Code Changes
- Make focused, purposeful changes
- Explain changes before making them
- Follow project conventions
- Consider impact on existing code

### Handling Interactive Git Commands
When using Helix (hx) as the default editor, some git commands that require interactive editing (like `git rebase --continue`) can cause issues in the Cursor environment. To work around this:

1. For merge conflict resolution:
   ```bash
   # Instead of just git rebase --continue, use:
   GIT_EDITOR=: git rebase --continue  # Skip editor for commit messages
   # Or
   git rebase --continue --no-edit     # Keep original commit messages
   ```

2. For interactive rebases:
   ```bash
   # Instead of git rebase -i main, use:
   GIT_SEQUENCE_EDITOR=: git rebase -i main  # Skip editor for rebase plan
   ```

3. For commit message editing:
   ```bash
   # Instead of git commit (which opens editor), use:
   git commit -m "type: message"       # Direct message
   # Or for multiline messages:
   git commit -m "type: message" -m "detailed description"
   ```

These workarounds help avoid situations where the AI assistant might get stuck waiting for an editor to close.

## Common Tasks

### Starting Development
```bash
# If using VS Code with Dev Containers:
code .  # VS Code will prompt to reopen in container

# If using GitHub Codespaces:
# Open the repository in Codespaces through GitHub
```

### Creating a New Feature Branch
```bash
git checkout -b feature/descriptive-name
```

### Creating a PR
```bash
# Create PR with GitHub MCP (preferred method)
# Use the mcp_github_create_pull_request function with:
# - owner: Repository owner (username or organization)
# - repo: Repository name
# - title: Descriptive PR title following conventional commits
# - head: Branch with your changes
# - base: Branch to merge into (usually main)
# - body: Detailed PR description
```

OR

```bash
# Alternative: Create PR with GitHub CLI
echo -e "Summary of changes\n\nDetailed description of changes:\n- Change 1\n- Change 2\n\nAdditional context or notes" | gh pr create --title "type: descriptive title" -F -
```

### Commit Messages
```bash
git commit -m "type(scope): descriptive message"
```
