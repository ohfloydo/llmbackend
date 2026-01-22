# Commit Message Generator Skill

A Claude Code skill that analyzes staged git changes and generates semantic, conventional commit messages automatically.

## Overview

This skill helps developers write consistent, meaningful commit messages following the [Conventional Commits](https://www.conventionalcommits.org/) specification. It analyzes your staged changes and suggests appropriate commit messages based on the type and scope of modifications.

## Features

- **Automatic Analysis**: Examines staged changes to understand what was modified
- **Smart Categorization**: Determines commit type (feat, fix, refactor, etc.) based on change patterns
- **Scope Detection**: Identifies affected components from file paths
- **Multiple Suggestions**: Offers primary and alternative commit messages
- **Best Practices**: Follows conventional commit format and industry standards
- **Detailed Guidance**: Provides inline documentation and examples

## Installation

### For Local Development

1. Copy the skill directory to your Claude Code skills folder:
   ```bash
   cp -r .claude/skills/commit-message-generator ~/.claude/skills/
   ```

2. Restart Claude Code or reload skills

### For Project-Specific Use

The skill is already available in this repository at:
```
.claude/skills/commit-message-generator/
```

## Usage

### Basic Usage

1. Stage your changes:
   ```bash
   git add <files>
   ```

2. Invoke the skill in Claude Code:
   ```
   /commit-message-generator
   ```

3. Review the suggested commit message(s) and use it to commit:
   ```bash
   git commit -m "feat(api): add user authentication endpoints"
   ```

### Example Workflow

```bash
# Make changes to your code
vim src/auth/jwt.py

# Stage the changes
git add src/auth/jwt.py

# In Claude Code, use the skill
/commit-message-generator

# Claude will analyze and suggest:
# "feat(auth): add JWT token generation and validation"

# Commit with the suggested message
git commit -m "feat(auth): add JWT token generation and validation"
```

## Commit Message Format

The skill generates messages following this structure:

```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

### Types

- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation changes
- **style**: Code style/formatting
- **refactor**: Code restructuring
- **perf**: Performance improvements
- **test**: Test changes
- **build**: Build system changes
- **ci**: CI/CD changes
- **chore**: Maintenance tasks

### Examples

**Feature Addition**:
```
feat(api): add rate limiting middleware

Implements token bucket algorithm with Redis backend
Configurable limits per user tier
```

**Bug Fix**:
```
fix(parser): handle empty CSV rows gracefully

Previously crashed on empty lines
Now skips empty rows and logs warning
```

**Refactoring**:
```
refactor(database): extract connection pooling logic

Move pool configuration to separate module
Improves testability and reusability
```

## How It Works

1. **Check Git Status**: Verifies repository and staged changes
2. **Analyze Diff**: Reads `git diff --cached` to understand modifications
3. **Pattern Matching**: Uses heuristics to determine change type:
   - New files → feat
   - Test modifications → test
   - Bug fixes → fix
   - Code reorganization → refactor
4. **Scope Extraction**: Identifies affected component from file paths
5. **Message Generation**: Creates conventional commit message
6. **Present Options**: Shows primary and alternative suggestions

## Configuration

The skill works out-of-the-box with no configuration needed. It adapts to your project structure automatically.

### Customization

To customize for your project, you can:

1. Edit the scope detection logic in `Skill.md`
2. Adjust type determination heuristics
3. Add project-specific conventions

## Best Practices

1. **Stage Related Changes**: Only stage changes for a single logical commit
2. **Review Suggestions**: Always review generated messages for accuracy
3. **Add Context**: Include body text for non-obvious changes
4. **Reference Issues**: Add issue numbers in the footer (e.g., "Fixes #123")
5. **Breaking Changes**: Note breaking changes in the footer

## Tips

- Use the skill before committing to ensure consistency
- Split unrelated changes into separate commits
- Provide additional context if the skill asks
- Refine suggestions to match your project's style

## Benefits

- **Consistency**: Maintains uniform commit message style
- **Clarity**: Clear, descriptive messages improve code history
- **Automation**: Reduces time spent writing commit messages
- **Best Practices**: Enforces conventional commit standards
- **Searchability**: Structured messages are easier to search and filter
- **Changelog Generation**: Enables automated changelog creation

## Troubleshooting

### No Staged Changes

If you see "no staged changes" error:
```bash
git add <files>
```

### Not in Git Repository

Ensure you're in a git repository:
```bash
git init  # if needed
```

### Unclear Change Type

If the skill is uncertain, it will ask for clarification:
- Provide more context about the change intent
- Describe what problem you're solving
- Mention if it's a new feature or bug fix

## Integration

This skill works well with:

- **Pre-commit hooks**: Validate commit message format
- **CI/CD pipelines**: Automated changelog generation
- **Code review**: Ensure commit message quality
- **Release management**: Generate release notes from commits

## Contributing

To improve this skill:

1. Edit `.claude/skills/commit-message-generator/Skill.md`
2. Test with various change types
3. Add examples for edge cases
4. Document new heuristics

## Version

**Version**: 1.0.0
**Last Updated**: 2026-01-22
**Claude Code Compatibility**: All versions

## License

This skill is part of the llmbackend project and follows the same license.

## Resources

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills)
- [Git Commit Best Practices](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project)

## Support

For issues or questions:
1. Check the examples in `Skill.md`
2. Review this README
3. Open an issue in the project repository

---

**Happy Committing! 🚀**
