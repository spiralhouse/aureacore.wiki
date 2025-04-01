# Testing GitHub Actions Workflows Locally

GitHub Actions are powerful for continuous integration and deployment, but testing changes locally before pushing them can save time and avoid unnecessary CI runs. This guide explains how to use [nektos/act](https://github.com/nektos/act) to test GitHub Actions workflows locally in the AureaCore project.

## Prerequisites

- Docker installed and running
- GitHub CLI (`gh`) installed and authenticated
- AureaCore repository cloned locally

## Setup

### Installing act

On macOS:

```bash
brew install act
```

On Linux:

```bash
curl -s https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash
```

### Authentication Setup

1. Create a directory for act configuration:

```bash
mkdir -p .act
```

2. Get a GitHub token using GitHub CLI:

```bash
gh auth token > .act/.github_token
```

3. Create a secrets file:

```bash
echo "GITHUB_TOKEN=$(cat .act/.github_token)" > .act/.secrets
```

4. Ensure the secrets files are ignored in `.gitignore`:

```
# Act (GitHub Actions local testing)
.act/.secrets
.act/.github_token
```

## Available Test Workflows

The repository includes the following test workflows in the `.act` directory:

- `.act/release-test.yml`: Tests the release workflow with simplified steps
- `.act/changelog-script-test.yml`: Tests the update-changelog.js script that handles CHANGELOG.md updates

## Creating Test Workflows

For complex workflows, it's helpful to create simplified test versions that mock external actions:

1. Create a test workflow file in the `.act` directory, for example `.act/release-test.yml`:

```yaml
name: Release Test

on:
  push:
    branches:
      - main

jobs:
  check-release:
    runs-on: ubuntu-latest
    outputs:
      should_release: ${{ steps.check.outputs.should_release }}
      version: ${{ steps.check.outputs.version }}
    steps:
      - uses: actions/checkout@v3
      
      - name: Mock version detection
        id: check
        run: |
          echo "Current version: 0.1.0"
          echo "Next version would be: 0.1.1"
          echo "should_release=true" >> "$GITHUB_OUTPUT"
          echo "version=0.1.1" >> "$GITHUB_OUTPUT"

  release:
    needs: check-release
    if: ${{ needs.check-release.outputs.should_release == 'true' }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        
      - name: Mock release process
        run: |
          echo "Creating release version ${{ needs.check-release.outputs.version }}"
          echo "Updating CHANGELOG.md"
          
      - name: Mock GitHub Release creation
        run: |
          echo "Creating GitHub Release v${{ needs.check-release.outputs.version }}"
```

For more complex workflows like our semantic versioning release workflow, create a more realistic mock:

```yaml
name: Release Test (Actual)

on:
  push:
    branches:
      - main
    paths-ignore:
      - 'CHANGELOG.md'
      - 'Cargo.toml'
      - 'Cargo.lock'

jobs:
  check-release:
    runs-on: ubuntu-latest
    outputs:
      should_release: ${{ steps.conventional-commits-release.outputs.release }}
      next_version: ${{ steps.conventional-commits-release.outputs.version }}
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0
      
      - name: Set up Rust
        run: |
          echo "Setting up Rust toolchain"
          echo "This is a mock for testing with act"
          
      - name: Check conventional commits for release
        id: conventional-commits-release
        run: |
          echo "Checking for conventional commits"
          echo "release=true" >> "$GITHUB_OUTPUT"
          echo "version=0.1.1" >> "$GITHUB_OUTPUT"
          echo "Would normally use TriPSs/conventional-changelog-action@v3"

  # More jobs...
```

## Running Workflows

### Listing Available Workflows

```bash
act -l
```

### Running a Full Workflow

```bash
act -W .act/release-test.yml --secret-file .act/.secrets --container-architecture linux/amd64
```

For Apple M-series chips, always specify the `--container-architecture linux/amd64` flag.

### Running a Specific Job

```bash
act -W .act/release-test.yml -j release --secret-file .act/.secrets --container-architecture linux/amd64
```

### Using Event Files

To simulate specific event triggers, create an event JSON file and reference it:

```bash
# Create event file (e.g., .act/event.json)
# Example for workflow_run event:
{
  "repository": {
    "name": "aureacore",
    "full_name": "spiralhouse/aureacore"
  },
  "workflow_run": {
    "conclusion": "success"
  }
}

# Run workflow with event file
act -W .act/release-test.yml --eventpath .act/event.json --container-architecture linux/amd64
```

## Tips and Best Practices

1. **Mock Complex Actions**: Replace GitHub Actions with simple shell commands for local testing.

2. **Use Descriptive Echo Statements**: Add clear echo statements to show what would happen in the real workflow.

3. **Test in Isolation**: Test specific jobs or parts of workflows to debug issues more effectively.

4. **Handle Secrets Carefully**: 
   - Never commit the `.act/.secrets` file or any tokens
   - Use `.gitignore` to prevent accidental commits
   - Regularly rotate your GitHub tokens

5. **M1/M2 Mac Compatibility**: Always specify `--container-architecture linux/amd64` on Apple Silicon Macs.

6. **Cleanup After Testing**: Use Docker's cleanup commands if you run many tests:
   ```bash
   docker system prune -f
   ```

## Troubleshooting

### Common Issues

1. **Missing Secret Error**:
   - Make sure your `.act/.secrets` file is correctly formatted
   - Use `--secret-file .act/.secrets` when running act

2. **Docker Permission Issues**:
   - Ensure Docker is running
   - Run with `sudo` if needed (Linux)

3. **GitHub Token Authentication Error**:
   - Regenerate your GitHub token
   - Ensure it has the necessary scopes (repo, workflow)

4. **Authentication Issues with Third-Party Actions**:
   - Consider creating mock versions of actions that require authentication
   - Use environment variables with `--env-file` to provide necessary context

### Getting Help

For more detailed information, refer to:
- [nektos/act GitHub Repository](https://github.com/nektos/act)
- [Act Documentation](https://github.com/nektos/act#commands) 