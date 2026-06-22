---
name: verify-release
description: |
  Verify Eclipse Che release artifacts and branches for a specific version.
  Use when the user wants to check if release artifacts are published, verify a release version,
  or check the status of a release.
  Triggers: "verify release", "check release artifacts", "verify artifacts for version",
  "check if version X.Y.Z is released", "verify release 7.75.0", "check release status"
version: 1.0.0
tools:
  - Read
  - Bash
---

# Eclipse Che Release Artifact Verification

This skill verifies that all Eclipse Che release artifacts and branches defined in `che-repositories.yaml` have been successfully published for a specific version.

## Purpose

Provides a quick, comprehensive status check of a release by verifying:
- Git branches created in each repository
- Container images published to quay.io
- NPM packages published to npmjs.org

## Usage

The user should provide a version number in the format `X.Y.Z` (e.g., 7.75.0).

**Examples**:
- `verify-release 7.75.0`
- "Verify release artifacts for version 7.75.0"
- "Check if version 7.75.1 is released"
- "What's the status of release 7.76.0?"

## Execution Steps

### Step 1: Parse and Validate Version

Extract the version from the user's input and validate the format:
- Expected format: `MAJOR.MINOR.BUGFIX` (e.g., 7.75.0)
- Pattern: `\d+\.\d+\.\d+`
- If invalid format provided, ask the user to provide the version in X.Y.Z format

### Step 2: Calculate Branch Name

From the version, calculate the release branch name:
- Version: `X.Y.Z` → Branch: `X.Y.x`
- Example: `7.75.0` → `7.75.x`
- Example: `7.75.1` → `7.75.x`
- Implementation: Extract first two components, append `.x`

### Step 3: Read che-repositories.yaml

Use the Read tool to read:
```
/home/mkuznets/projects/claude/che-release/che-repositories.yaml
```

Parse the YAML structure to extract:
- Projects organized by phases (identified by `# phase N` comments)
- For each project:
  - `fullname`: GitHub repository path (e.g., `eclipse-che/che-server`)
  - `release`: Array containing `branch` and/or `tag`
  - `artifacts`: Array of artifact objects with `type` and `name` fields

### Step 4: Source Verification Utilities

Use Bash tool to source the utility functions:
```bash
source /home/mkuznets/projects/claude/che-release/utils/util.sh
```

This provides access to:
- `verifyContainerExists()`: Sets global `containerExists` (1=found, 0=not found)
- `verifyNpmJsPackageExists()`: Sets global `packageExists` (1=found, 0=not found)

### Step 5: Verify Each Project

Iterate through projects grouped by phase. For each project:

#### A. Verify Branch (if `branch` in release array)

Use git ls-remote to check if the branch exists:
```bash
branch_count=$(git ls-remote --heads https://github.com/{fullname}.git {branch} | wc -l)
# Returns: 1 if exists, 0 if not
```

Example:
```bash
branch_count=$(git ls-remote --heads https://github.com/eclipse-che/che-server.git 7.75.x | wc -l)
if [[ $branch_count -eq 1 ]]; then
    echo "Branch found"
else
    echo "Branch not found"
fi
```

#### B. Verify Artifacts (if artifacts array exists)

For each artifact in the project's artifacts array:

**Container Images** (`type: image`):
```bash
source /home/mkuznets/projects/claude/che-release/utils/util.sh
verifyContainerExists "{image_name}:{version}"
if [[ ${containerExists} -eq 1 ]]; then
    echo "Image found"
else
    echo "Image not found"
fi
```

Example:
```bash
verifyContainerExists "quay.io/eclipse/che-server:7.75.0"
echo "Result: $containerExists"
```

**NPM Packages** (`type: npmjs`):
```bash
source /home/mkuznets/projects/claude/che-release/utils/util.sh
verifyNpmJsPackageExists "{package_name}@{version}"
if [[ ${packageExists} -eq 1 ]]; then
    echo "Package found"
else
    echo "Package not found"
fi
```

Example:
```bash
verifyNpmJsPackageExists "@eclipse-che/devworkspace-generator@7.75.0"
echo "Result: $packageExists"
```

### Step 6: Generate Formatted Report

Format the output grouped by phase with visual indicators:

```
Release Verification for version {VERSION}
==========================================

Phase {N} ({count} projects)
----------------------------
{fullname}
  ✓ Branch {branch}
  ✓ {artifact_name}
  ✗ {artifact_name} [NOT FOUND]

(continue for all projects in phase)

(repeat for all phases)

Summary
-------
Branches: {found}/{total} created ({percentage}%)
Artifacts: {found}/{total} published ({percentage}%)
{If missing artifacts:}
  Missing artifacts:
    - {artifact_1}
    - {artifact_2}
    - ...
```

## Important Notes

### YAML Structure Quirks

1. **Phase markers**: Phases are identified by comment lines like `# phase 1`, `# phase 2`, etc.

2. **Malformed artifact entry**: At lines 48-49, there's a formatting quirk:
   ```yaml
   - type: npmjs
   - name: "@eclipse-che/devworkspace-generator"
   ```
   This should be interpreted as a single artifact with both `type` and `name` properties.

3. **Projects without artifacts**: Some projects (e.g., `configbump`, `kubernetes-image-puller`) only create branches with no artifacts. Display these as:
   ```
   che-incubator/configbump
     ✓ Branch 7.75.x
     (no artifacts)
   ```

4. **Mixed release types**: Some projects have `release: [branch, tag]`, others only `[branch]`. We only verify branch creation, not tag creation.

### Verification Function Behavior

- Functions set global variables rather than returning values
- `verifyContainerExists()` sets `containerExists` (1 or 0)
- `verifyNpmJsPackageExists()` sets `packageExists` (1 or 0)
- These are point-in-time checks with NO retry/timeout
- For quick checks, this is appropriate; users can re-run if needed

### Known Bug (not affecting this skill)

There's a bug at line 180 in `verifyNpmJsPackagexistsWithTimeout()` (note: with timeout) where it checks `${containerExists}` instead of `${packageExists}`. We use the non-timeout version `verifyNpmJsPackageExists()`, so this doesn't affect our skill.

## Error Handling

- If version format is invalid, ask the user to provide format X.Y.Z
- If `che-repositories.yaml` cannot be read, report error and exit
- If `util.sh` cannot be sourced, report error and exit
- If network errors occur during verification, continue checking remaining artifacts
- Continue checking ALL artifacts even if some checks fail
- Report all results, including failures

## Output Requirements

- Use clear visual formatting with ✓ (U+2713) and ✗ (U+2717) symbols
- Group by phase to mirror the release process structure
- Show project fullname for each entry
- For projects with no artifacts, show "(no artifacts)"
- Always include a summary section with statistics
- If any artifacts are missing, list them explicitly in the summary
- Format should be scannable and easy to read

## Performance Characteristics

- Expected execution time: ~15-20 seconds for typical release
- No retry/timeout loops - single check per item
- Network requests:
  - ~1 API call per container image (quay.io)
  - ~1 API call per NPM package (npmjs.org)
  - ~1 git ls-remote call per repository
  - Total: ~25-30 API calls for typical release

## Example Verification Calls

```bash
# Source utilities
source /home/mkuznets/projects/claude/che-release/utils/util.sh

# Check branch
git ls-remote --heads https://github.com/eclipse-che/che-server.git 7.75.x | wc -l

# Check container
verifyContainerExists "quay.io/eclipse/che-server:7.75.0"
echo $containerExists

# Check NPM package
verifyNpmJsPackageExists "@eclipse-che/devworkspace-generator@7.75.0"
echo $packageExists
```

## Future Enhancements (not currently implemented)

Users can achieve these through other means:
- **Watch mode**: Use `/loop 5m verify-release 7.75.0` to poll
- **Phase filtering**: Manually specify which phases to check
- **JSON output**: Parse the text output if needed for automation
