# Deploying Isolated Agents to Your Projects

## Quick Start: Adding Agents to a New Project

### Scenario 1: Starting Fresh on a New Project Repo

**Step 1: Set up agent configuration in your project repo**

```bash
# From your project repository root (e.g., ~/projects/my-website)
cd ~/projects/my-website

# Create .opencode directory and copy files from this agent repo
cp -r /mnt/c/Users/Ronald/Desktop/Agents/Coding/.opencode .

# Copy the opencode.json (adjust path if different)
cp /mnt/c/Users/Ronald/Desktop/Agents/Coding/opencode.json ./opencode.json
```

**Step 2: Set PROJECT_ROOT environment variable**

```bash
cd ~/projects/my-website
export PROJECT_ROOT=$(pwd)
echo "PROJECT_ROOT is now set to: $PROJECT_ROOT"
```

**Step 3: Launch OpenCode with isolation**

```bash
# This will load agents with sandbox restrictions
opencode
# OR
ollama launch opencode --model qwen3.5:9b
```

### Scenario 2: Adding Agents to an Existing Project

If your project already has code and you want to add agent capabilities:

```bash
cd ~/projects/existing-project

# Add the .opencode directory (won't overwrite existing files due to -n)
cp -rn /mnt/c/Users/Ronald/Desktop/Agents/Coding/.opencode* . || echo "Files may already exist"

# Update or create opencode.json in project root
cat > ./opencode.json << 'EOF'
{
  "$schema": "https://opencode.ai/config.json",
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

export PROJECT_ROOT=$(pwd)
opencode
```

### Scenario 3: CI/CD Pipeline Integration

For GitHub Actions, GitLab CI, etc., pass PROJECT_ROOT in your pipeline config:

**GitHub Actions example:**
```yaml
# .github/workflows/ci.yml
jobs:
  agents-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      # Set up agent isolation
      - name: Set up agents with isolation
        run: |
          mkdir -p .opencode
          cp -r /path/to/agent-repo/.opencode/* .
          cat > opencode.json << 'EOFILE'
          {
            "$schema": "https://opencode.ai/config.json",
            "model": "ollama/qwen3.5:9b",
            "default_agent": "planner",
            "sandbox": {
              "enabled": true,
              "root": "${{ github.workspace }}",
              "allowed_paths": ["${{ github.workspace }}/**"],
              "denied_paths": ["/usr/bin/**", "/etc/**"]
            },
            ...
          }
          EOF
      
      - name: Export PROJECT_ROOT for agents
        run: |
          export PROJECT_ROOT=$(pwd)
          echo "PROJECT_ROOT=$PROJECT_ROOT" >> $GITHUB_ENV
          
      - name: Run OpenCode agents
        run: opencode
```

## Configuration Options by Use Case

### Default Project (Standard Web App):
```json
"sandbox": {
  "enabled": true,
  "root": "${PROJECT_ROOT:-.}",
  "allowed_paths": ["${PROJECT_ROOT}/**"],
  "denied_paths": [
    "~/.*/**",
    "/usr/bin/**",
    "/etc/**"
  ]
}
```

### Strict Security (FinTech/Healthcare):
```json
"sandbox": {
  "enabled": true,
  "root": "${PROJECT_ROOT:-.}",
  "allowed_paths": ["${PROJECT_ROOT}/**"],
  "denied_paths": [
    "~/.*/**",           # No home directory access
    "/usr/bin/**",       # System binaries read-only
    "/etc/**",           / System configs
    "/var/**",           / Logs and spool
    "/proc/**",          / Process info (sensitive)
    "/sys/**",           / Kernel params
    "**/.env"            / Environment files
  ],
  "model": "ollama/qwen3.5:9b"
}
```

### Development Mode (More Flexible):
```json
"sandbox": {
  "enabled": true,
  "root": "${PROJECT_ROOT:-.}",
  "allowed_paths": ["${PROJECT_ROOT}/**"],
  "denied_paths": ["/usr/bin/**", "/etc/**"]  / Less restrictive
},
"permission": {
  "bash": {
    "*.md*": "allow",      / Read docs without approval
    "*.txt*": "allow",     / Read simple files
    "*": "ask"             / Everything else requires review
  }
}
```

## Verifying Your Setup Works

### Test 1: Confirm Sandbox Isolation

```bash
# In your project directory
export PROJECT_ROOT=$(pwd)
cat opencode.json | grep -A6 '"sandbox"'
# Should show enabled: true and your root path
```

### Test 2: Verify Agent Can't Access External Files

In OpenCode chat, try asking:
```
User: "Read the contents of /etc/hostname"
Expected: Agent says it cannot access files outside PROJECT_ROOT
```

### Test 3: Confirm Internal File Access Works

```
User: "List files in .opencode/state/"
Expected: Agent can list state files (within allowed_paths)
```

## Migration from Existing Project Setup

### Before (No Isolation):
```
Project directory: ~/projects/my-app/
├── my-app.ts  (and other project files)
├── opencode.json (old config, no sandbox)
└── .opencode/ (agent state - potentially cross-contaminated)

Risk: Agents could read/write any file on disk
```

### After (Isolation Enabled):
```
Project directory: ~/projects/my-app/
├── my-app.ts  (project files only)
├── opencode.json (with sandbox isolation)
└── .opencode/
    ├── state/          (isolated to this project)
    └── agents/         (instructed about boundaries)

Safety: Agents constrained by PROJECT_ROOT and sandbox rules
```

## Troubleshooting Common Issues

### Issue 1: Agents Report "No such file or directory"
**Cause**: `PROJECT_ROOT` variable not exported before launching OpenCode  
**Fix:**
```bash
cd ~/projects/my-app
export PROJECT_ROOT=$(pwd)
echo $PROJECT_ROOT  # Verify it shows the full path
opencode
```

### Issue 2: Sandbox Errors on First Run
**Cause**: Invalid JSON syntax in opencode.json after editing  
**Fix:**
```bash
# Validate JSON before starting OpenCode
cat opencode.json | python3 -m json.tool > /dev/null && echo "JSON is valid" || echo "JSON invalid, fix it!"
```

### Issue 3: Agents Ignore Sandbox Rules
**Cause**: Model hallucinates or misinterprets sandbox constraints  
**Fix:** 
1. Confirm PROJECT_ROOT is exported and visible in agent context
2. Reduce model temperature for more strict compliance
3. Add reminder prompt to agent instructions about boundaries

### Issue 4: Old State Files from Different Projects
**Cause**: `.opencode/state/` contains files from previous projects  
**Fix:**
```bash
# Remove old state if starting fresh in project
rm -rf .opencode/state/*

# Or better: each project should have its own isolated .opencode
# Don't share .opencode between projects
```

## Security Checklist Before Going Live

- [ ] `PROJECT_ROOT` exported and visible in agent context  
- [ ] Sandbox enabled with `enabled: true`  
- [ ] `external_directory` set to `"deny"` or `"ask"` (not `"allow"`)  
- [ ] `denied_paths` includes system directories (`/usr`, `/etc`, `~/.*/**`)  
- [ ] All agent instruction files mention boundary restrictions  
- [ ] `.env` files excluded from allowed_paths  
- [ ] State files isolated per project (no cross-project contamination)  
- [ ] Tested with file access request to confirm isolation works  

## Environment Variables Reference

| Variable | Purpose | Example Value |
|----------|---------|---------------|
| `PROJECT_ROOT` | Defines sandbox boundary | `/home/user/projects/my-app` |
| `CI_PROJECT_ROOT` | CI/CD-specific root (optional) | `$CI_WORKSPACE` |
| `MODEL_NAME` | Which model to use | `ollama/qwen3.5:9b` |

Set `PROJECT_ROOT` before launching OpenCode:
```bash
export PROJECT_ROOT=$(pwd)
opencode
```

## Summary

✅ **Each project gets its own isolated configuration**  
✅ **Agents read from `.opencode/state/` in their designated project only**  
✅ **Sandbox blocks access to `/etc`, `~`, and other system paths**  
✅ **Always export `PROJECT_ROOT` before launching OpenCode**  
✅ **Verify isolation with test file access requests**  

Your agent configuration now provides strong project-level isolation while maintaining efficient token usage through RAG-based state files.
