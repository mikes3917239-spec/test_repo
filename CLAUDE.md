# CLAUDE.md - AI Assistant Guidelines

This document provides guidance for AI assistants working with this repository.

## Repository Overview

**Status**: New repository (initialized, awaiting project setup)
**Location**: `/home/user/test_repo`

## Quick Reference

```bash
# Common commands (to be updated as project develops)
# git status          - Check current state
# git add .           - Stage changes
# git commit -m ""    - Commit changes
# git push -u origin <branch>  - Push to remote
```

## Project Structure

```
test_repo/
├── CLAUDE.md          # This file - AI assistant guidelines
└── (awaiting project initialization)
```

## Development Guidelines

### Code Style & Conventions

When this project is initialized, follow these general best practices:

1. **Consistency**: Match existing code style and patterns in the codebase
2. **Simplicity**: Prefer simple, readable solutions over clever ones
3. **Documentation**: Add comments only where logic isn't self-evident
4. **Testing**: Write tests for new functionality when a test framework is present

### Git Workflow

1. **Branching**: Work on feature branches prefixed with `claude/`
2. **Commits**: Write clear, descriptive commit messages
3. **Push**: Always use `git push -u origin <branch-name>`
4. **Pull Requests**: Create PRs against the main branch with clear descriptions

### Commit Message Format

```
<type>: <short description>

<optional longer description>

<optional footer>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

## Security Considerations

- Never commit secrets, API keys, or credentials
- Review changes for security vulnerabilities before committing
- Be cautious with user input handling and data validation

## File Organization Patterns

When adding files, follow these conventions:

- **Source code**: Place in `src/` directory
- **Tests**: Place in `tests/` or alongside source with `.test.` suffix
- **Configuration**: Keep in project root
- **Documentation**: Use `docs/` for detailed documentation

## AI Assistant Best Practices

When working with this repository:

1. **Read before editing**: Always read files before making changes
2. **Understand context**: Explore related files to understand the codebase
3. **Minimal changes**: Only make changes directly related to the task
4. **No over-engineering**: Keep solutions focused and simple
5. **Verify changes**: Run tests and linting when available
6. **Track progress**: Use TodoWrite for multi-step tasks

## Updating This File

This CLAUDE.md should be updated when:

- Project structure changes significantly
- New development workflows are established
- Important conventions are introduced
- Build/test commands are added

---

*Last updated: 2026-01-28*
*Repository status: Awaiting initial project setup*
