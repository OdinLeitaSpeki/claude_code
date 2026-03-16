# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Project Status

This repository is currently in its initial state — no source files have been committed yet. This document will be updated as the project evolves.

## Repository Information

- **Remote**: `http://local_proxy@127.0.0.1:44705/git/OdinLeitaSpeki/claude_code`
- **Default development branch pattern**: `claude/<description>-<session-id>`

## Git Workflow

### Branch Naming

Feature branches follow the convention:
```
claude/<short-description>-<session-id>
```

Example: `claude/add-claude-documentation-Yqrag`

### Commit Conventions

- Write clear, descriptive commit messages in the imperative mood (e.g., "Add user authentication", not "Added user authentication")
- Keep the subject line under 72 characters
- Reference issue numbers when applicable

### Push Instructions

Always push with the upstream flag:
```bash
git push -u origin <branch-name>
```

- Branch names must start with `claude/` and end with the matching session ID, or the push will fail with a 403 error
- On network failures, retry up to 4 times with exponential backoff: 2s, 4s, 8s, 16s

### Fetch / Pull

Prefer fetching specific branches:
```bash
git fetch origin <branch-name>
git pull origin <branch-name>
```

Retry up to 4 times with exponential backoff on network failures.

## AI Assistant Guidelines

### General Principles

- **Read before editing**: Always read a file before modifying it
- **Minimal changes**: Only change what is necessary; avoid unrelated refactors or cleanups
- **No speculative features**: Do not add features, error handling, or abstractions for hypothetical future requirements
- **Security first**: Avoid introducing OWASP Top 10 vulnerabilities (XSS, SQL injection, command injection, etc.)
- **No unnecessary files**: Do not create documentation files (README, etc.) unless explicitly asked

### Code Style (update as the project defines its own conventions)

- Follow the conventions already present in the codebase
- Match indentation style (tabs vs spaces) of surrounding files
- Do not add docstrings, comments, or type annotations to code you did not change

### Testing

- Run existing tests before and after changes to confirm nothing is broken
- Add tests only when explicitly requested or when a test file already exists for the module being changed

### Dependency Management

- Do not add new dependencies without explicit approval
- Prefer built-in language/framework utilities over third-party packages for simple tasks

## Development Setup

> This section should be updated once the project stack is defined.

Typical setup steps to document here:
1. Clone the repository
2. Install dependencies (e.g., `npm install`, `pip install -r requirements.txt`)
3. Copy environment variables (e.g., `cp .env.example .env`)
4. Run the development server
5. Run tests

## Project Structure

> This section should be updated once source files are added.

Document key directories and their purpose here, for example:
```
src/          # Application source code
tests/        # Test files
docs/         # Additional documentation
scripts/      # Utility / build scripts
```

## Environment Variables

> Document required environment variables here as they are introduced.

| Variable | Description | Required |
|----------|-------------|----------|
| *(none yet)* | | |
