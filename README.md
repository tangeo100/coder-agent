# Coding Agent Configuration Repo

This repository provides version-controlled agent configuration for OpenCode workflows. It's the single source of truth for all agent configurations across your projects.

## Quick Start

### Option 1: Automatic Setup (Recommended)

Create a global symlink once, and it works in all your projects:

```bash
# Clone or copy this repo to your preferred location
git clone <PATH_TO_YOUR_AGENT_REPO_URL> coding-agent-repo
cd coding-agent-repo

# Create global config symlink (works everywhere)
ln -sf coding-agent-repo/opencode.json ~/opencode.json
```

Now in **any** project directory:

```bash
cd /path/to/your/project
export PROJECT_ROOT=$(pwd)
opencode
```

### Option 2: Per-Project Setup (With Symlinks)

If you want project-level backups or team sharing:

```bash
cd /path/to/your/project
cp ../coding-agent-repo/init-opencode .
./init-opencode
export PROJECT_ROOT=$(pwd)
opencode
```

The init script creates:
- `.opencode-config.json` → symlink to main config (for git tracking)
- `.opencode/agents/` → agent definitions with sandbox rules
- `.opencode/state/` → isolated task plans per project

## How It Works

When you run `opencode`:

1. **OpenCode finds config** at `~/opencode.json` (or project-level equivalent)
2. **Loads orchestrator** as the default agent
3. **Sandbox is enforced** - agents can only access files in `PROJECT_ROOT`
4. **Workflow executes**: User → Orchestrator → Planner → Code Cycles

## Agent Workflow

```
┌─────────────────────────────────────┐
│  PROJECT ROOT (PROJECT_ROOT)        │
│  ├── .opencode/                     │
│  │   ├── state/      ← Task plans   │
│  │   └── agents/       ← Rules      │
│  ├── src/                ← Code     │
│  └── tests/              ← Tests    │
└─────────────────────────────────────┘

Blocks: /etc/**, ~/.* (hidden), /usr/bin/**, external dirs
```

### Agent Roles

| Agent | Role | Default Mode |
|-------|------|--------------|
| **orchestrator** | Main entry point, task breakdown | primary |
| **pm** | Requirements analysis | default |
| **planner** | Architecture planning | default |
| **coder** | Code implementation | default |
| **reviewer** | Quality review & bug checking | default |
| **security** | OWASP Top 10, auth, crypto | default |
| **tester** | Test execution & reporting | default |

**Workflow Flow:** User Request → Orchestrator → Planner → Code→Review→Security→Tester Cycles

## Security Features

- **Sandbox isolation**: Agents constrained to `PROJECT_ROOT`
- **Denied paths**: System directories, hidden files, `/etc/**`, `/usr/bin/**`
- **External access denied**: No curl/wget without approval
- **Git operations allowed**: status, diff, log for repo management

## Configuration

The main config (`opencode.json`) supports:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen3.5:9b",
  "default_agent": "orchestrator",
  "sandbox": {
    "enabled": true,
    "root": "${PROJECT_ROOT:-.}",
    "allowed_paths": ["${PROJECT_ROOT}/**"],
    "denied_paths": ["~/.*/**", "/usr/bin/**", "/etc/**"]
  },
  "permission": {
    "websearch": "ask",
    "external_directory": "deny",
    "bash": { "*": "ask" }
  }
}
```

### Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `PROJECT_ROOT` | Sandbox boundary | `/home/user/my-project` |
| `CODE_AGENT_REPO` | Override agent repo path | `/custom/path/agents` |

Set `PROJECT_ROOT` before launching OpenCode:
```bash
export PROJECT_ROOT=$(pwd)
opencode
```

## Verification

Check your setup is working:

```bash
# Verify orchestrator is default
cat ~/opencode.json | grep '"default_agent": "orchestrator"'

# Check OpenCode starts correctly
cd <PROJECT_PATH>
export PROJECT_ROOT=$(pwd)
opencode --help | head -3
# Shows: > orchestrator · qwen3.5:9b
```

## Files in This Repo

- `opencode.json` - Main configuration
- `init-opencode` - Setup script for projects
- `.opencode/agents/*.md` - Agent instructions (symlinked per project)
- `.opencode/state/template.md` - Task plan template

**That's it!** Copy these to your projects, set up the global symlink once, and you're ready to go.

## Need Help?

The agents read from `.opencode/state/` for context. Each task maintains its own plan file with requirements, progress, and outputs tracked automatically.

**Happy coding!** 🚀
