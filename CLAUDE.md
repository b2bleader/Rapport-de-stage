# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**Name:** Rapport-de-stage
**Description:** This repository is currently empty — no source files, build configuration, or documentation have been committed yet. The name "Rapport-de-stage" is French for "Internship Report", suggesting this project is intended for an internship report or related documentation/code.

> **Note for AI assistants:** This repository has no commits and no tracked files. Do not assume any structure, language, or framework. Ask the user or wait for files to be added before making structural assumptions.

## Current State

- No source code
- No build system
- No tests
- No CI/CD configuration
- No README or other documentation

## Git Setup

- **Remote:** `b2bleader/Rapport-de-stage`
- **Default working branch convention:** Feature branches prefixed with `claude/`
- **Commit signing:** SSH key signing is enabled — do not bypass signing with `--no-gpg-sign`

## Git Workflow

```
# Always work on a feature branch
git checkout -b <branch-name>

# Stage specific files (avoid git add -A)
git add <specific-files>

# Commit with a descriptive message
git commit -m "short summary

Optional longer explanation if needed."

# Push to remote
git push -u origin <branch-name>
```

- **Never push directly to `main` or `master`**
- **Never force-push** without explicit user instruction
- **Never skip commit hooks** (`--no-verify`)
- **Never amend an existing commit** unless explicitly asked

## Development Conventions (to be established)

Since the project is empty, conventions will be defined as files are added. When the project type is known, update this file with:

- Language and framework versions
- Code style / linting rules
- How to run the project locally
- How to run tests
- Build and deployment steps

## Working with an Empty Repository

When adding the first files:

1. Determine the project type from the user's intent
2. Add a `.gitignore` appropriate for the language/framework
3. Add a `README.md` describing the project
4. Update this `CLAUDE.md` to reflect the actual structure

## Updating This File

Keep this file up to date whenever:
- New tools, languages, or frameworks are added
- Build or test commands change
- Important conventions are established
- The project structure significantly changes
