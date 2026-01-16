---
description: Generate a compact PR message by comparing current branch with master/main branch
---

You are generating a Pull Request (PR) message by analyzing the differences between the current branch and the master/main branch.

## Goal
Compare the current branch with master/main and generate a concise PR message with:
- A conventional commit-style title (feat:, fix:, etc.)
- A small, compact paragraph describing the changes

## Steps to Generate PR Message

### 1. Identify the Base Branch
First, determine which base branch to compare against (could be main or master):

```bash
# Check if master or main exists
git branch -a | grep -E "(master|main)"

# Get the current branch name
git branch --show-current

# Try to determine which base branch exists
git show-ref --verify --quiet refs/heads/main && BASE_BRANCH=main || BASE_BRANCH=master
# Or check both:
git show-ref --verify --quiet refs/heads/main && echo "main exists" || echo "main not found"
git show-ref --verify --quiet refs/heads/master && echo "master exists" || echo "master not found"
```

### 2. Get the Diff Summary
Analyze what changed between current branch and the base branch (main or master):

```bash
# Try main first, fallback to master
BASE_BRANCH=$(git show-ref --verify --quiet refs/heads/main && echo "main" || echo "master")

# Show file changes summary
git diff $BASE_BRANCH --stat

# Show commit log differences
git log $BASE_BRANCH..HEAD --oneline

# Get a summary of changes
git diff $BASE_BRANCH --shortstat
```

### 3. Analyze the Changes
Examine the actual code changes to understand the nature of the PR:

```bash
# Determine base branch
BASE_BRANCH=$(git show-ref --verify --quiet refs/heads/main && echo "main" || echo "master")

# Show diff of all changes
git diff $BASE_BRANCH

# Get list of changed files
git diff --name-only $BASE_BRANCH
```

### 4. Generate PR Title
Based on the changes, determine the appropriate conventional commit type:

**Common types**:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code formatting, whitespace, etc.
- `refactor:` - Code restructuring without changing functionality
- `perf:` - Performance improvements
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks, dependencies, build config
- `ci:` - CI/CD changes
- `build:` - Build system changes

**Title format**: `type: brief description`
- Keep it under 50-60 characters
- Use lowercase
- Use imperative mood ("add" not "added")
- No period at the end

### 5. Generate PR Body
Create a compact paragraph (2-4 sentences) that:
- Summarizes what changed
- Explains why (if relevant)
- Mentions key files or areas affected
- Keeps it concise and readable

## Analysis Process

When this command is executed:

1. **Determine base branch**:
   - Check if `master` or `main` exists
   - Use whichever exists (prefer `main` if both exist, but handle either)

2. **Analyze changes**:
   - Review file changes and their types
   - Look at commit messages in the branch
   - Understand the scope of changes

3. **Categorize the PR**:
   - Determine if it's a feature, fix, refactor, etc.
   - Identify the primary focus of the changes

4. **Generate compact message**:
   - Create a clear, concise title
   - Write a brief paragraph explaining the changes

## Output Format

After analysis, present the PR message in this format:

```
## PR Title
[type]: [brief description]

## PR Description
[Compact paragraph (2-4 sentences) describing the changes, what was modified, and why if relevant.]
```

### Example Output:

```
## PR Title
feat: add user authentication with JWT tokens

## PR Description
This PR introduces JWT-based authentication to the application. It adds login and registration endpoints, middleware for token validation, and updates the user model to support password hashing. The implementation follows the existing API patterns and includes basic error handling.
```

## Final Step

After generating the PR message:
1. Present the title and description
2. Ask if the user wants to copy it or make any adjustments
3. If they want to use it, provide it in a format ready for GitHub/GitLab/etc.

---

Now, analyze the current branch compared to master/main and generate the PR message.
