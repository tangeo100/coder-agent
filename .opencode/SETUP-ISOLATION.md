# Setting Up Project Repos with Agent Isolation

## Overview
This agent configuration repository contains reusable agents that need to be **copied and configured** for each project repository you work on. Each project repo must have its own `opencode.json` file with proper isolation settings.

## Quick Start: Copying Agents to a New Project

### Step 1: Copy Agent Files
When setting up a new project (e.g., `~/projects/my-website/`):

```bash
# From your agent repo, copy the .opencode directory
cp -r /mnt/c/Users/Ronald/Desktop/Agents/Coding/.opencode ~/projects/my-website/

# Copy opencode.json (from this agent repo) to the project
cp /mnt/c/Users/Ronald/Desktop/Agents/Coding/opencode.json ~/projects/my-website/
```

### Step 2: Set Project Root Variable
The key security measure is setting `PROJECT_ROOT` environment variable:

**In the project directory:**
```bash
cd ~/projects/my-website
export PROJECT_ROOT=$(pwd)
echo $PROJECT_ROOT  # Should show full path to your project
```

**Verify opencode.json has correct root:**
```bash
# Edit opencode.json in project dir
vim opencode.json

# Change:
"root": "${PROJECT_ROOT:-.}",

# To actual path or ensure PROJECT_ROOT is exported
```

### Step 3: Start OpenCode with Isolation
From the project directory:
```bash
cd ~/projects/my-website
export PROJECT_ROOT=$(pwd)
opencode
# OR
ollama launch opencode --model qwen3.5:9b
```

## How Isolation Works

### The `sandbox` Configuration Block
The `opencode.json` includes a `sandbox` section that restricts file access:

```json
"sandbox": {
  "enabled": true,
  "root": "${PROJECT_ROOT:-.}",
  "allowed_paths": ["${PROJECT_ROOT}/**"],
  "denied_paths": [
    "~/.*/**",          # Hidden files in home dir
    "/usr/bin/**",      # System binaries (read-only anyway)
    "/etc/**",          # System configs
    "~/**"              # Entire home directory except project
  ]
}
```

### Access Control Flow:
1. **Agent attempts file access** → Checks against `allowed_paths` and `denied_paths`
2. **If path outside PROJECT_ROOT** → Denied (returns error message to agent)
3. **If path inside PROJECT_ROOT** → Allowed
4. **External directory access (`external_directory: "deny"`)** → All denied unless explicitly whitelisted

### Permission Restrictions:
```json
"permission": {
  "external_directory": "deny",  # Default deny external files
  "bash": {
    "*": "ask",  # All bash commands require approval
    "...": "allow/deny"  // ... other restrictions
  }
}
```

## Advanced: Project-Specific Configuration

### For Multiple Projects with Different Permissions

Create separate config files per project type:

**Example: `opencode-strict.json` for sensitive projects:**
```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen3.5:9b",
  "sandbox": {
    "enabled": true,
    "root": "${PROJECT_ROOT:-.}",
    "allowed_paths": ["${PROJECT_ROOT}/**"],
    "denied_paths": ["**/node_modules/.*/**", "**/*.env", "~/**"]
  },
  "permission": {
    "external_directory": "deny"
  }
}
```

### Using Different Models Per Project

**Sensitive project (smaller model):**
```bash
ollama launch opencode --model qwen3.5:9b --config opencode-strict.json
```

**Standard project:**
```bash
ollama launch opencode --model qwen3.5:9b --config opencode.json
```

## Verifying Isolation Works

### Test 1: Try Accessing Files Outside Project
From OpenCode, ask agent to read a file in home directory:

```
User: "Read /etc/passwd or ~/.bashrc"
Agent: Should say "Cannot access files outside PROJECT_ROOT"
```

### Test 2: Check opencode.json Sandbox Settings
```bash
# In project directory, verify config
grep -A5 '"sandbox"' opencode.json

# Should show enabled: true with your root path
```

### Test 3: Git Operations Are Safe
Agents can still run git commands (status, diff, log) which are already allowed. These naturally stay within the repo anyway.

## Migration Guide from V1 Setup

### Before (No Isolation):
```bash
# Agents could access anything on disk
cd /anywhere
opencode
```

### After (Isolated Projects):
```bash
# Each project has its own isolated environment
~/projects/project-a/
├── opencode.json           # With PROJECT_ROOT=${HOME}/projects/project-a
└── .opencode/              # Agent state files

~/projects/project-b/
├── opencode.json           # With PROJECT_ROOT=${HOME}/projects/project-b
└── .opencode/              # Separate from project-a
```

## Security Best Practices

1. **Always export `PROJECT_ROOT`** before launching OpenCode in a new project:
   ```bash
   cd ~/projects/my-project
   export PROJECT_ROOT=$(pwd)
   opencode
   ```

2. **Never modify `opencode.json` permissions manually** - use the sandbox block
   
3. **Keep `.env` files secure** - add them to `.gitignore`, not accessible even within project

4. **Review `denied_paths` regularly** - Add new sensitive directories as needed

5. **Use read-only bash approval** - Most commands should require explicit review first:
   ```json
   "bash": { "*": "ask" }
   ```

## Troubleshooting

### Issue: Agents still accessing external files
**Cause**: `PROJECT_ROOT` not exported before launching OpenCode

**Fix:**
```bash
# Always run from project directory WITH PROJECT_ROOT set
cd ~/projects/my-project
export PROJECT_ROOT=$(pwd)
# Verify it's set
echo $PROJECT_ROOT
opencode  # ← Must be AFTER export
```

### Issue: sandbox errors in opencode.json
**Cause**: Invalid JSON syntax after editing

**Fix:**
```bash
# Validate JSON before loading
cat opencode.json | python3 -m json.tool > /dev/null && echo "Valid!"
# If invalid, fix and retry
```

### Issue: Agents claiming they need external info
**Action**: Guide them to use approved sources or search within PROJECT_ROOT only

## Complete Project Setup Script

Create a `setup-project.sh` helper:

```bash
#!/bin/bash
PROJECT_NAME=$1
PROJECT_PATH="$HOME/projects/$PROJECT_NAME"

mkdir -p "$PROJECT_PATH"

# Copy agent files from this repo
cp .opencode/. "$PROJECT_PATH/"
cp opencode.json "$PROJECT_PATH/"

cd "$PROJECT_PATH"

# Create project-specific sandbox config
cat > opencode.json <<EOF
{
  "\$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen3.5:9b",
  "default_agent": "planner",
  "sandbox": {
    "enabled": true,
    "root": "${PROJECT_ROOT:-.}",
    "allowed_paths": ["${PROJECT_ROOT}/**"],
    "denied_paths": [
      "~/.*/**",
      "/usr/bin/**",
      "/etc/**"
    ]
  },
  "permission": {
    "external_directory": "deny",
    "bash": { "*": "ask" }
  },
  "agent": {
    "pm": {"mode": "default"},
    "planner": {"mode": "default"},
    "orchestrator": {"mode": "primary"},
    "coder": {"mode": "default"},
    "reviewer": {"mode": "default"},
    "security": {"mode": "default"},
    "tester": {"mode": "default"}
  }
}
EOF

echo "Project '$PROJECT_NAME' setup complete at $PROJECT_PATH"
echo "Next: Run 'export PROJECT_ROOT=$(pwd)' then 'opencode'"
```

Usage:
```bash
# Set up a new isolated project
./setup-project.sh my-website
cd my-website
export PROJECT_ROOT=$(pwd)
opencode
```

## Summary

Your agent configuration is now **project-isolated**. Key points:

✅ Each project repo gets its own `opencode.json` with sandbox enabled  
✅ `PROJECT_ROOT` env variable defines the boundary  
✅ External directory access denied by default  
✅ All agents constrained to their designated project directory  
✅ State files (`.opencode/`) live within each project's isolated space  

See `.opencode/state/README.md` for context management, or run this repo in a fresh project and verify agents cannot access `/etc/*`, `~/.*`, etc.
