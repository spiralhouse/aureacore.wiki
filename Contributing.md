# Contributing to AureaCore

Thank you for your interest in contributing to AureaCore! This guide will help you get started with the development process.

## Development Workflow

1. **Fork the Repository**
   - Fork the repository on GitHub
   - Clone your fork locally

2. **Set Up Development Environment**
   - Follow the instructions in the [Getting Started](Getting-Started) guide
   - Use the dev container if possible for consistent environment

3. **Create a Feature Branch**
   - Create a branch for your feature/fix
   - Use a descriptive name with a prefix: `feat/`, `fix/`, `docs/`, etc.
   ```bash
   git checkout -b feat/my-new-feature
   ```

4. **Implement Changes**
   - Follow the [Test-Driven Development](#test-driven-development) approach
   - Adhere to the [Coding Standards](#coding-standards)
   - Update documentation as needed

5. **Submit a Pull Request**
   - Push your branch to your fork
   - Create a pull request to the main repository
   - Fill out the PR template with details about your changes

## Test-Driven Development

AureaCore follows Test-Driven Development (TDD) practices:

1. **Write the Test First**
   - Start with a failing test that defines the expected behavior
   - Consider edge cases and error conditions
   - Use descriptive test names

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

## Coding Standards

### Rust Style Guide

- Follow the [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)
- Use `rustfmt` for consistent formatting (`task format` or `cargo fmt`)
- Use `clippy` for linting (`task lint` or `cargo clippy`)
- Aim for idiomatic Rust code

### Commit Guidelines

AureaCore follows [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Types include:
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc)
- `refactor`: Code changes that neither fix bugs nor add features
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Routine tasks, maintenance, etc.

Example:
```
feat(registry): implement service validation

Added schema validation to the service registry to ensure service
configurations are valid before being registered.

Closes #123
```

### Documentation

- Update documentation when making changes
- Add docstrings to public API elements
- Use Markdown for all documentation
- Include examples where appropriate

## PR Review Process

1. **Automated Checks**
   - CI will run tests, formatting, and linting
   - All checks must pass before merging

2. **Code Review**
   - At least one approval is required
   - Address reviewer comments
   - Make requested changes in new commits

3. **Merge**
   - PR will be merged after approval
   - Use squash merge for cleaner history

## Getting Help

If you have questions or need help:
- Check existing issues on GitHub
- Create a new issue for questions or discussions
- Reach out through project communication channels

Thank you for contributing to AureaCore!
