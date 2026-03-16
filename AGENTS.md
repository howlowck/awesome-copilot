# AGENTS.md — Guidance for AI Coding Agents

This file provides context for AI coding agents working with this repository.

## Repository Purpose

This is a **GitHub Copilot plugin marketplace** that references plugins hosted
in external repositories. It does not contain plugin source code directly.

## Key Files

- `plugins/external.json` — The registry of external plugins. Each entry follows
  the Claude Code plugin marketplace spec with `name`, `description`, `version`,
  `author`, `source`, and other metadata fields.
- `README.md` — User-facing documentation.
- `CONTRIBUTING.md` — Contribution guidelines.

## Editing `plugins/external.json`

When adding or modifying entries:

1. Validate that JSON is well-formed.
2. Ensure `name` is unique, lowercase, and uses hyphens.
3. Ensure `source.repo` points to a valid, publicly accessible GitHub repository.
4. Keep entries sorted alphabetically by `name`.

## Build & Validation

```bash
# Validate external.json is well-formed
node -e "JSON.parse(require('fs').readFileSync('plugins/external.json','utf8')); console.log('OK')"
```
