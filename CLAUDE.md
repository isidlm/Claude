# CLAUDE.md - AI Assistant Guide for the Claude Repository

## Repository Overview

**Repository Name:** Claude
**Status:** Newly initialized repository
**Current State:** Empty project ready for development

This repository is currently in its initial state with only basic Git structure and a README file. This document serves as a comprehensive guide for AI assistants working on this codebase.

---

## Repository Structure

### Current Structure
```
/home/user/Claude/
├── .git/                    # Git version control directory
├── README.md                # Project README (minimal)
└── CLAUDE.md               # This file - AI assistant guide
```

### Recommended Structure (To Be Implemented)
As the project grows, consider organizing it with a standard structure:
```
/home/user/Claude/
├── .git/                    # Git version control
├── .github/                 # GitHub workflows, issue templates, etc.
├── src/                     # Source code
├── tests/                   # Test files
├── docs/                    # Documentation
├── config/                  # Configuration files
├── .gitignore              # Git ignore patterns
├── README.md               # Project documentation
├── CLAUDE.md               # This AI assistant guide
└── [build configs]         # Package.json, tsconfig, etc.
```

---

## Git Workflow

### Branch Strategy

**Main Branch:** To be determined (typically `main` or `master`)

**Feature Branches:**
- Follow the pattern: `claude/[feature-name]-[session-id]`
- Current working branch: `claude/claude-md-micerk50su0j92m9-01FhYDyGM2qbpTAgaqfR3uCR`
- Always develop on feature branches, never directly on main

### Commit Guidelines

**Commit Message Format:**
```
<type>: <subject>

<body (optional)>

<footer (optional)>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `style`: Code style changes (formatting, etc.)

**Best Practices:**
- Write clear, descriptive commit messages
- Focus on the "why" rather than the "what"
- Keep commits atomic and focused
- Reference issues/PRs when applicable

### Push Protocol

**CRITICAL:** Always use `git push -u origin <branch-name>`
- Branch names MUST start with `claude/` and end with the matching session ID
- Pushing to branches without this format will fail with 403 error
- Retry failed pushes up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

**Example:**
```bash
git push -u origin claude/feature-name-sessionid123
```

---

## Development Guidelines

### Code Quality Standards

**General Principles:**
1. **Avoid Over-Engineering**
   - Only implement what is explicitly requested
   - Don't add features beyond the scope
   - Keep solutions simple and focused
   - Three lines of similar code is better than premature abstraction

2. **Security First**
   - Always check for OWASP Top 10 vulnerabilities
   - Validate input at system boundaries
   - Avoid command injection, XSS, SQL injection
   - Never commit secrets or credentials

3. **No Unnecessary Additions**
   - Don't add comments to unchanged code
   - Don't refactor code outside the scope
   - Don't add error handling for impossible scenarios
   - Trust internal code and framework guarantees

4. **Clean Up Unused Code**
   - Delete unused code completely
   - No backwards-compatibility hacks unless necessary
   - No `// removed` comments or unused variable renaming
   - Keep the codebase clean and maintainable

### Testing Guidelines

**When tests are added:**
- Write tests for new features
- Ensure existing tests pass before committing
- Use descriptive test names
- Follow AAA pattern: Arrange, Act, Assert
- Keep tests simple and focused

### Documentation Standards

**Code Documentation:**
- Add comments only where logic is not self-evident
- Use clear variable and function names
- Prefer self-documenting code over excessive comments
- Update documentation when changing functionality

**Project Documentation:**
- Keep README.md up to date with project purpose and setup
- Document any complex architectural decisions
- Maintain this CLAUDE.md file as the project evolves

---

## Tool Usage Best Practices

### File Operations
- **Reading:** Use `Read` tool instead of `cat/head/tail`
- **Editing:** Use `Edit` tool instead of `sed/awk`
- **Writing:** Use `Write` tool instead of `echo >` or `cat <<EOF`
- **Searching:** Use `Grep` for content, `Glob` for file patterns
- **Exploring:** Use `Task` tool with `Explore` agent for codebase discovery

### Task Management
- Use `TodoWrite` for multi-step tasks
- Mark todos as completed immediately after finishing
- Keep exactly ONE task in_progress at a time
- Update todo list in real-time as work progresses

### Parallel Execution
- Call independent tools in parallel when possible
- Use single message with multiple tool calls
- Run sequential operations with `&&` in Bash
- Maximize efficiency through parallel execution

---

## Project-Specific Conventions

### To Be Established
As the project develops, add specific conventions here:
- [ ] Programming language(s) and version(s)
- [ ] Framework and library choices
- [ ] Code style guide (ESLint, Prettier, etc.)
- [ ] Testing framework and coverage requirements
- [ ] Build and deployment processes
- [ ] Environment setup instructions
- [ ] API conventions and patterns
- [ ] Database schema and migration strategy
- [ ] Error handling patterns
- [ ] Logging and monitoring approaches

---

## Common Tasks and Workflows

### Starting New Development

1. **Ensure you're on the correct branch:**
   ```bash
   git status
   git checkout -b claude/feature-name-sessionid
   ```

2. **Check for existing work:**
   ```bash
   git log --oneline
   git diff main...HEAD
   ```

3. **Plan your work:**
   - Use TodoWrite to create task list
   - Break down complex tasks into steps
   - Mark tasks as in_progress/completed as you work

### Committing Changes

1. **Review changes:**
   ```bash
   git status
   git diff
   ```

2. **Stage relevant files:**
   ```bash
   git add <files>
   ```

3. **Create descriptive commit:**
   ```bash
   git commit -m "$(cat <<'EOF'
   type: Brief description

   More detailed explanation if needed
   EOF
   )"
   ```

4. **Push to remote:**
   ```bash
   git push -u origin <branch-name>
   ```

### Creating Pull Requests

1. **Understand the full scope:**
   ```bash
   git log --oneline main..HEAD
   git diff main...HEAD
   ```

2. **Ensure branch is up to date:**
   ```bash
   git fetch origin
   git status
   ```

3. **Create PR:**
   ```bash
   gh pr create --title "Title" --body "$(cat <<'EOF'
   ## Summary
   - Bullet point summary

   ## Test plan
   - [ ] Testing checklist
   EOF
   )"
   ```

---

## Current Repository State

**Last Updated:** November 24, 2025

**Branch:** `claude/claude-md-micerk50su0j92m9-01FhYDyGM2qbpTAgaqfR3uCR`

**Commits:** 1 (Initial commit)

**Files:**
- README.md (basic project name)
- CLAUDE.md (this file)

**Status:** Clean working directory

**Next Steps:**
1. Define project purpose and scope
2. Choose tech stack and framework
3. Set up project structure
4. Configure build tools and linters
5. Establish testing framework
6. Create initial implementation

---

## Important Reminders for AI Assistants

### Always Remember:
✅ Read files before modifying them
✅ Use specialized tools (Read/Edit/Write) instead of bash for file operations
✅ Be proactive with TodoWrite for complex tasks
✅ Keep commits atomic and well-described
✅ Never push to main without permission
✅ Avoid over-engineering and unnecessary features
✅ Delete unused code completely
✅ Validate security at system boundaries
✅ Make parallel tool calls when possible
✅ Update this CLAUDE.md as the project evolves

### Never:
❌ Guess at file contents - always read first
❌ Add features not explicitly requested
❌ Use bash for file operations (cat/echo/sed)
❌ Create files unnecessarily - prefer editing
❌ Add comments to unchanged code
❌ Use backwards-compatibility hacks
❌ Commit secrets or credentials
❌ Push to wrong branch format
❌ Skip reading files before editing
❌ Add emojis unless explicitly requested

---

## Maintenance

This CLAUDE.md file should be updated whenever:
- Project structure changes significantly
- New conventions or patterns are established
- Tech stack or frameworks are added/changed
- Development workflows are modified
- Important architectural decisions are made

Keep this document as a single source of truth for AI assistants working on this codebase.
