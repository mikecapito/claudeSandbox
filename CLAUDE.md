# CLAUDE.md

This file provides guidance to AI assistants (Claude Code and similar tools) working in this repository.

## Repository Overview

**Repository**: mikecapito/claudeSandbox
**Branch convention**: Feature branches follow the pattern `claude/<description>-<session-id>`

This is a sandbox/development repository. As the project grows, update this file to reflect the actual stack, structure, and conventions in use.

## Git Workflow

### Branch Strategy

- Development happens on feature branches: `claude/<description>-<session-id>`
- Never push directly to `main` or `master` without explicit permission
- Always push with: `git push -u origin <branch-name>`

### Commit Conventions

Write clear, descriptive commit messages that explain *why* a change was made, not just what changed:

```
Add user authentication middleware

Validates JWT tokens on protected routes and attaches the decoded
user payload to req.user for downstream handlers.
```

- Use imperative mood in the subject line ("Add", "Fix", "Update")
- Keep subject lines under 72 characters
- Add a blank line between subject and body when body is needed

### Push Protocol

- Use `git push -u origin <branch-name>`
- Branch names must start with `claude/` and end with the matching session ID
- On network failure, retry up to 4 times with exponential backoff: 2s, 4s, 8s, 16s

## Development Principles

### Code Quality

- Write the minimum code needed to solve the problem — avoid over-engineering
- Don't add features, refactors, or "improvements" beyond what was explicitly requested
- Prefer editing existing files over creating new ones
- Delete unused code rather than commenting it out or adding backwards-compatibility shims
- Only add comments where the logic is not self-evident

### Error Handling

- Only validate at system boundaries (user input, external APIs, file I/O)
- Trust internal code and framework guarantees — don't add defensive checks for impossible states
- Don't add fallbacks or retries for scenarios that can't happen

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities
- Never commit secrets, credentials, API keys, or `.env` files
- Validate and sanitize all input arriving from external sources

## File Structure Conventions

As this project evolves, document the directory layout here. For example:

```
src/          # Application source code
tests/        # Test files, mirroring src/ structure
docs/         # Project documentation
scripts/      # Build, deploy, and utility scripts
```

## Running the Project

*Update this section once a stack is chosen.*

Common commands to document here:
- Install dependencies
- Run development server
- Run tests
- Build for production
- Lint / format code

## Testing

- Write tests for new functionality
- Tests live alongside or mirroring the source they cover
- Run the full test suite before committing
- Don't commit code that breaks existing tests

## Environment Setup

*Update this section with actual setup steps once the stack is determined.*

Document here:
- Required runtime versions (Node, Python, Go, etc.)
- Environment variables needed (reference `.env.example`, never real values)
- Any required external services or dependencies

## Working with This Repository

### Before Starting Work

1. Ensure you are on the correct feature branch
2. Pull latest changes: `git pull origin <branch-name>`
3. Understand the existing code before modifying it — read relevant files first

### Making Changes

1. Read files before editing them
2. Make focused, minimal changes
3. Verify changes don't break existing functionality
4. Commit with a clear message

### Finishing Work

1. Confirm all changes are committed
2. Push to the designated feature branch
3. Do not push to unintended branches
