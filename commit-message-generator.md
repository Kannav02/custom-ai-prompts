---
description: Analyze git history and generate conventional commit messages for staged changes
---

You are generating conventional commit messages based on git history analysis and current staged changes.

## 🎯 Goal
Analyze existing commit patterns in the repository and generate conventional commit messages for current staged changes that match the established style and structure.

## 📋 Steps to Generate Commit Messages

### 1. Analyze Existing Commit History
Use bash commands to examine the git commit history:

```bash
# Get recent commit messages to understand patterns
git log --oneline -20

# Get detailed commit messages to see conventional format usage
git log --format="%h %s%n%b%n---" -10

# Check if there are any specific patterns in commit messages
git log --format="%s" -50 | head -20
```

### 2. Examine Current Changes
Analyze what's currently staged:

```bash
# Show staged changes
git status

# Show diff of staged changes
git diff --cached

# Show summary of changed files
git diff --cached --stat
```

### 3. Generate Conventional Commit Messages
Based on the analysis, generate commit messages following the conventional commit specification:

**Format**: `type(scope): description`

**Common types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code formatting, missing semi colons, etc
- `refactor`: Code changes that neither fix a bug nor add a feature
- `perf`: Performance improvements
- `test`: Adding missing tests
- `chore`: Maintenance tasks

**Rules**:
- Use lowercase for type
- Scope is optional (use parentheses after type)
- Description starts with lowercase letter
- Keep description under 50 characters when possible
- Use imperative mood ("add" not "added" or "adds")

### 4. Generate Multiple Options
Provide 2-3 commit message options with explanations:

1. **Primary option** - Best match based on changes and historical patterns
2. **Alternative option** - Different focus or scope
3. **Detailed option** - With body and footer if needed

## 🔍 Analysis Commands to Run

When this command is executed:

1. **Analyze commit history patterns**:
   - Look at recent commits for style consistency
   - Identify commonly used types and scopes
   - Check if the project uses specific conventions

2. **Examine current changes**:
   - Review staged files and changes
   - Identify the nature of changes (feature, fix, refactor, etc.)
   - Determine appropriate scope if applicable

3. **Generate commit messages**:
   - Match the discovered patterns
   - Follow conventional commits specification
   - Provide multiple well-reasoned options

## 📝 Output Format

After analysis, present:

```
## Commit Message Analysis

### Current Changes Summary:
- [Brief summary of what changed]

### Repository Commit Patterns:
- [Observed patterns from git history]

### Recommended Commit Messages:

**Option 1 (Recommended):**
```
feat(auth): add OAuth2 provider integration
```
*Rationale: This matches the existing feature scope pattern and accurately describes the new authentication capability.*

**Option 2 (Alternative):**
```
feat: implement OAuth2 authentication
```
*Rationale: Broader scope, focuses on the overall feature without specifying the auth module.*

**Option 3 (Detailed):**
```
feat(auth): add OAuth2 provider integration

This change introduces OAuth2 authentication support through popular providers
including Google, GitHub, and Microsoft. It includes new middleware, routes,
and user account linking functionality.

Closes #123
```
*Rationale: Complete commit with body for significant feature addition.*

### Recommended Action:
Use Option 1 - it follows the repository's established pattern of using
feature-specific scopes and provides clear, concise description.
```

## 🎯 Final Step

After presenting the options, ask the user which commit message they prefer or if they'd like to use one directly with:

```bash
git commit -m "selected-commit-message"
```

If the user wants to use a specific option, execute the commit command with their chosen message.