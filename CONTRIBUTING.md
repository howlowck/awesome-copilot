# Contributing

Thank you for your interest in contributing to this Copilot plugin marketplace!

## Adding an External Plugin

All plugins in this marketplace are sourced from external repositories.
To add a plugin:

1. **Fork this repository** and create a new branch.
2. **Edit `plugins/external.json`** — append a new entry with the required fields:

   | Field         | Required | Description                                    |
   | ------------- | -------- | ---------------------------------------------- |
   | `name`        | Yes      | Unique plugin identifier (lowercase, hyphens)  |
   | `description` | Yes      | Brief description of the plugin                |
   | `version`     | Yes      | Semver version string                          |
   | `author`      | Yes      | Object with at least `name`                    |
   | `homepage`    | No       | URL to the plugin's homepage                   |
   | `keywords`    | No       | Array of discovery tags                        |
   | `license`     | Yes      | SPDX license identifier                        |
   | `repository`  | Yes      | URL to the source repository                   |
   | `source`      | Yes      | Source locator (see below)                     |

3. **Source types** — use one of:

   - **GitHub**: `{ "source": "github", "repo": "owner/repo", "path": ".github/plugins/name" }`
   - **Git URL**: `{ "source": "url", "url": "https://example.com/repo.git" }`
   - **npm**: `{ "source": "npm", "package": "@scope/pkg", "version": "1.0.0" }`

4. **Submit a pull request** with a clear description of the plugin.

## Plugin Repository Layout

The external repository should contain a plugin directory at the path specified in `source.path`.
A typical layout inside the plugin repo:

```
.github/plugins/my-plugin/
├── plugin.json    # Plugin metadata (name, agents, skills, etc.)
├── agents/        # Agent definition files (.agent.md)
└── skills/        # Skill folders with SKILL.md
```

## Quality Guidelines

- Ensure the external repo is publicly accessible.
- Verify the plugin works with GitHub Copilot before submitting.
- Use clear, descriptive names and keywords.

## Code of Conduct

Be respectful and constructive. Contributions that violate responsible AI
principles, compromise security, or enable malicious activities will not be accepted.

## License

By contributing, you agree that your contributions are licensed under the MIT License.
