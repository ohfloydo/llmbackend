---
name: commit-message-generator
description: Analyzes staged changes and generates conventional commit messages following the format type(scope): subject
---

# Commit Message Generator

## Purpose

Analyzes staged git changes and generates semantically meaningful commit messages following the Conventional Commits specification. This skill helps maintain consistency in commit history and makes it easier to understand project changes at a glance.

## How It Works

This skill follows a systematic approach to generate high-quality commit messages:

1. **Check Repository Status**: Verifies you're in a git repository and identifies staged changes
2. **Analyze Changes**: Examines `git diff --cached` to understand what was modified
3. **Categorize Changes**: Determines the type of change (feat, fix, chore, etc.) based on file patterns and modifications
4. **Identify Scope**: Determines the affected module or component from file paths
5. **Generate Message**: Creates a concise, descriptive commit message following conventional format
6. **Provide Options**: Offers multiple message variants if appropriate

## Usage

Simply invoke the skill:
```
/commit-message-generator
```

The skill will automatically:
- Check for staged changes
- Analyze the diff content
- Propose one or more commit messages
- Allow you to select or modify the suggested message

## Conventional Commit Format

```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

### Valid Types

- **feat**: A new feature for the user
- **fix**: A bug fix
- **docs**: Documentation only changes (README, comments, etc.)
- **style**: Changes that don't affect code meaning (formatting, whitespace, semicolons)
- **refactor**: Code change that neither fixes a bug nor adds a feature
- **perf**: Code change that improves performance
- **test**: Adding missing tests or correcting existing tests
- **build**: Changes to build system or external dependencies
- **ci**: Changes to CI configuration files and scripts
- **chore**: Other changes that don't modify src or test files

### Scope Guidelines

The scope should be:
- A noun describing a section of the codebase
- Enclosed in parentheses after the type
- Optional but recommended for clarity
- Examples: `auth`, `parser`, `api`, `ui`, `database`

### Subject Guidelines

- Use imperative mood: "add feature" not "added feature" or "adds feature"
- Don't capitalize the first letter
- No period at the end
- Keep it concise (ideally under 50 characters)
- Be specific about what changed

## Decision Making Process

### Determining the Type

The skill uses these heuristics to determine commit type:

1. **feat**: New files, new functions/classes, new features
   - Adding new endpoints, modules, or capabilities
   - Example: New authentication system, new API endpoint

2. **fix**: Bug fixes, error handling improvements
   - Correcting logic errors
   - Fixing crashes or unexpected behavior
   - Example: Null pointer fixes, validation corrections

3. **docs**: Only documentation changes
   - README updates
   - Comment additions
   - Documentation files
   - Example: Update installation guide

4. **refactor**: Code restructuring without behavior change
   - Renaming variables/functions
   - Extracting methods
   - Reorganizing code structure
   - Example: Extract validation into separate module

5. **test**: Test-related changes
   - Adding new tests
   - Fixing broken tests
   - Example: Add unit tests for parser

6. **chore**: Maintenance tasks
   - Dependency updates
   - Configuration changes
   - Build script modifications
   - Example: Update .gitignore, upgrade dependencies

### Determining the Scope

The skill analyzes file paths to identify the affected component:

- `src/auth/*` → scope: `auth`
- `src/api/*` → scope: `api`
- `tests/*` → scope: `test`
- `docs/*` → scope: `docs`
- Multiple unrelated areas → no scope or `core`

## Examples

### Example 1: New Feature
**Changes**: Added JWT authentication middleware
```
feat(auth): add JWT token validation middleware

Implements token validation for protected routes
Includes refresh token support
```

### Example 2: Bug Fix
**Changes**: Fixed null pointer in email validator
```
fix(validator): prevent null pointer in email validation

Handle edge case where email field is undefined
Add null check before regex matching
```

### Example 3: Refactoring
**Changes**: Extracted validation logic into separate module
```
refactor(api): extract request validation to dedicated module

Move validation logic from controllers to validators/
Improves code organization and reusability
```

### Example 4: Documentation
**Changes**: Updated README installation instructions
```
docs(readme): update installation instructions for Python 3.12

Add compatibility notes
Include virtual environment setup
```

### Example 5: Multiple Files
**Changes**: Updated multiple API endpoints with consistent error handling
```
feat(api): add consistent error handling across endpoints

Implement standard error response format
Add error codes for better client handling
Update error messages for clarity
```

### Example 6: Dependency Update
**Changes**: Updated requirements.txt with new package versions
```
chore(deps): update Python dependencies

Upgrade Flask to 3.0.0
Update SQLAlchemy to 2.0.23
```

## Best Practices

1. **Be Specific**: "fix parsing error" → "fix(parser): handle empty CSV rows"
2. **Use Imperative Mood**: "add feature" not "added" or "adding"
3. **Include Context**: Add body for non-obvious changes
4. **One Concern Per Commit**: If multiple unrelated changes, suggest splitting
5. **Reference Issues**: Include "Fixes #123" in footer if applicable

## Analysis Strategy

When analyzing changes, the skill will:

1. **Read the diff** to understand:
   - Which files changed
   - How many lines added/removed
   - Nature of changes (new code, deletions, modifications)

2. **Identify patterns**:
   - New files = likely feat or test
   - Modified tests = likely test or fix
   - Documentation files = docs
   - Config files = chore

3. **Assess impact**:
   - Small changes = concise message
   - Large changes = include body with details
   - Breaking changes = note in footer

4. **Generate options**:
   - Primary suggestion (most likely type)
   - Alternative suggestions if ambiguous
   - Ask user for clarification if needed

## Error Handling

If the skill encounters issues:

- **No staged changes**: Prompts to stage changes first with `git add`
- **Not a git repo**: Informs that directory must be a git repository
- **Complex changes**: May ask for user input to clarify intent
- **Multiple concerns**: Suggests splitting into multiple commits

## Integration with Workflow

This skill works well with:

1. **Before committing**: Generate message, review, then commit
2. **PR preparation**: Ensure all commits follow conventions
3. **Code review**: Check commit messages for clarity
4. **Release notes**: Conventional commits enable automated changelog generation

## Tips for Better Messages

- **Start broad, then narrow**: "feat(api): add user endpoints" → "feat(api): add user registration endpoint"
- **Avoid vague terms**: "fix bug" → "fix(auth): prevent token expiration race condition"
- **Think about the reader**: Someone reading git history should understand the change
- **Link related changes**: Mention issue numbers, related PRs
- **Breaking changes**: Always note in footer: "BREAKING CHANGE: ..."

## Output Format

The skill will present commit messages in this format:

```
Suggested commit message:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
feat(api): add rate limiting to authentication endpoints

Implements token bucket algorithm
Configurable limits per user tier
Includes Redis caching for performance
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Alternative: feat(auth): add rate limiting middleware
```

You can then:
- Accept the suggestion
- Ask for modifications
- Provide additional context for refinement
