# 🤖 Awesome Copilot

A GitHub Copilot plugin marketplace that curates agents, skills, and instructions from external repositories.

## 🚀 What is this?

This repository serves as a **plugin marketplace** for GitHub Copilot customizations.
Rather than bundling plugin source code directly, it references plugins hosted in
external repositories — making it easy to discover, install, and update curated
Copilot extensions.

## 📦 Plugins

Plugins are installable packages that bundle related agents and skills.
All plugins in this marketplace are sourced from external repositories.

Browse available plugins in [`plugins/external.json`](plugins/external.json).

### Installing Plugins

Add this marketplace to your Copilot CLI:

```bash
copilot plugin marketplace add <owner>/awesome-copilot
```

Then install any plugin:

```bash
copilot plugin install <plugin-name>@awesome-copilot
```

## 📖 Repository Structure

```
├── plugins/
│   └── external.json   # External plugin registry
├── docs/               # Documentation
├── CONTRIBUTING.md      # Contribution guidelines
├── AGENTS.md            # Guidance for AI coding agents
└── README.md            # This file
```

## 🔧 How It Works

This marketplace uses the **external plugin** pattern from the
[awesome-copilot](https://github.com/github/awesome-copilot) ecosystem.
Each entry in `plugins/external.json` points to a plugin hosted in another
GitHub repository, following the
[Claude Code plugin marketplace spec](https://code.claude.com/docs/en/plugin-marketplaces#plugin-entries).

### External Plugin Entry Format

```json
{
  "name": "my-plugin",
  "description": "What the plugin does",
  "version": "1.0.0",
  "author": { "name": "Author Name" },
  "homepage": "https://github.com/owner/repo",
  "keywords": ["tag1", "tag2"],
  "license": "MIT",
  "repository": "https://github.com/owner/repo",
  "source": {
    "source": "github",
    "repo": "owner/repo",
    "path": ".github/plugins/my-plugin"
  }
}
```

Supported source types:

- **GitHub**: `{ "source": "github", "repo": "owner/repo", "ref": "v1.0.0" }`
- **Git URL**: `{ "source": "url", "url": "https://gitlab.com/team/plugin.git" }`
- **npm**: `{ "source": "npm", "package": "@scope/package", "version": "1.0.0" }`

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add or update external plugin entries.

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
