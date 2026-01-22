# LLM Backend

A Python-based backend project for developing Claude Code skills and LLM-powered tools.

## Overview

This repository contains custom skills for Claude Code, focusing on developer productivity and code quality tools.

## Available Skills

### Commit Message Generator

An intelligent skill that analyzes staged git changes and generates semantic, conventional commit messages automatically.

**Location**: `.claude/skills/commit-message-generator/`

#### Features

- Analyzes staged changes to understand modifications
- Generates conventional commit messages (type, scope, subject)
- Provides multiple message suggestions
- Follows best practices and industry standards
- Supports all conventional commit types (feat, fix, docs, etc.)

#### Quick Start

1. Stage your changes:
   ```bash
   git add <files>
   ```

2. Invoke the skill in Claude Code:
   ```
   /commit-message-generator
   ```

3. Use the suggested commit message:
   ```bash
   git commit -m "feat(api): add user authentication endpoints"
   ```

#### Documentation

- [Skill README](.claude/skills/commit-message-generator/README.md) - Complete usage guide
- [Examples](.claude/skills/commit-message-generator/examples/EXAMPLES.md) - Real-world examples
- [Skill Definition](.claude/skills/commit-message-generator/Skill.md) - Full skill instructions

## Project Structure

```
llmbackend/
├── .claude/
│   └── skills/
│       └── commit-message-generator/
│           ├── Skill.md           # Core skill definition
│           ├── README.md          # Usage documentation
│           └── examples/
│               └── EXAMPLES.md    # Example commit messages
├── .gitignore
└── README.md
```

## Installation

### For Local Development

Clone the repository:
```bash
git clone <repository-url>
cd llmbackend
```

### Install Skill Globally

Copy the skill to your Claude Code skills directory:
```bash
cp -r .claude/skills/commit-message-generator ~/.claude/skills/
```

## Usage

### Commit Message Generator

The commit message generator helps maintain consistent, meaningful commit messages:

1. **Make code changes**
2. **Stage changes**: `git add <files>`
3. **Invoke skill**: `/commit-message-generator` in Claude Code
4. **Review suggestion**: Claude analyzes changes and suggests message
5. **Commit**: Use suggested message with `git commit`

#### Example Workflow

```bash
# Edit files
vim src/auth/jwt.py

# Stage changes
git add src/auth/jwt.py

# In Claude Code
/commit-message-generator

# Suggested output:
# feat(auth): add JWT token validation middleware
#
# Implements token validation for protected routes
# Includes refresh token support

# Commit with suggestion
git commit -m "feat(auth): add JWT token validation middleware"
```

## Conventional Commit Format

All commit messages follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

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

## Development

### Adding New Skills

1. Create skill directory: `.claude/skills/<skill-name>/`
2. Create `Skill.md` with YAML frontmatter and instructions
3. Add `README.md` with usage documentation
4. Include examples if helpful
5. Test the skill in Claude Code

### Contributing

1. Create a feature branch: `git checkout -b feature/skill-name`
2. Develop your skill
3. Test thoroughly
4. Commit with conventional messages (use the skill!)
5. Push and create a pull request

## Benefits

### Consistent Commit History

- Standardized commit message format
- Easy to search and filter commits
- Clear understanding of changes

### Improved Collaboration

- Team members follow same conventions
- Code reviews are easier
- Project history is more readable

### Automated Tooling

- Generate changelogs automatically
- Semantic versioning based on commits
- Better release management

## Requirements

- Claude Code CLI
- Git repository
- Python 3.10+ (for future backend features)

## Resources

- [Claude Code Documentation](https://code.claude.com/docs)
- [Claude Code Skills Guide](https://code.claude.com/docs/en/skills)
- [Conventional Commits Specification](https://www.conventionalcommits.org/)
- [Git Best Practices](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project)

## License

[Add your license here]

## Support

For issues or questions:
1. Check the skill documentation
2. Review examples
3. Open an issue in this repository

## Roadmap

Future skills planned:
- Code review assistant
- Test generator
- Documentation generator
- Refactoring suggestions
- Security analyzer

---

**Built with Claude Code**