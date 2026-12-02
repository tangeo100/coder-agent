# Setup Verification Checklist

This document verifies that the coding agent workflow is correctly configured.

## ✅ Git-Tracked Repository Location
```
/mnt/c/Users/Ronald/Desktop/Agents/Coding/
```

Contains:
- `opencode.json` - Main configuration (copied to shared location)
- `.opencode/agents/*.md` - Agent definitions (copied to shared location)
- `README.md` - Documentation
- `init-opencode` - Setup script for repositories
- `.gitignore` - Prevents committing generated files

## ✅ Shared Runtime Configuration Location
```
/mnt/c/Users/Ronald/Desktop/Repos/coding-agent/
```

Contains:
- `opencode.json` - Symlinked from git repo or copied (active config)
- `.opencode/agents/*.md` - All agent definition files (7 agents + README)

## ✅ Repository Initialization (`rat-racer`)
```
/mnt/c/Users/Ronald/Desktop/Repos/rat-racer/
```

Configuration includes:
- `.opencode-config.json` → symlink to `../coding-agent/opencode.json`
- `.opencode/agents/*.md` → symlinks to agent definitions
- `.opencode/state/` - Directory for task plans and state files

## ✅ Agent Roles (per README)

| Agent | Role | Config File |
|-------|------|--------------|
| **pm** (Product Manager) | Requirements analysis, scope clarification | `pm.md` |
| **planner** (Default Entry Point) | Architecture planning, writes plans to state file | `planner.md` |
| **orchestrator** | Manages workflow loop, runs coder→reviewer→security→tester cycles | `orchestrator.md` |
| **coder** | Code implementation based on approved plans | `coder.md` |
| **reviewer** | Bug checking, quality review | `reviewer.md` |
| **security** | OWASP Top 10, auth, crypto checks | `security.md` |
| **tester** | Test execution and reporting | `tester.md` |

## ✅ Workflow Flow

```
User request → planner (default entry point) 
               ↓
          asks pm (if requirements unclear)
               ↓
         writes plan to .opencode/state/
               ↓
         calls orchestrator
               ↓
    ┌─────────────────────────┐
    │ Coder → Reviewer →      │
    │ Security → Tester       │
    │   (3 cycles max loop)   │
    └─────────────────────────┘
                    ↓
               Task complete
```

## ✅ Init Script Usage

To initialize ANY repository with this configuration:

```bash
cd /path/to/repo
../init-opencode  # Runs from ~/Repos/
opencode          # Start OpenCode
```

The script automatically:
- Creates `.opencode-config.json` symlink to shared config
- Creates `.opencode/agents/` directory with symlinks to agent definitions
- Uses absolute paths to ensure symlinks work correctly

## ✅ Configuration Verification Commands

```bash
# Check git-tracked repo has all required files
ls -la /mnt/c/Users/Ronald/Desktop/Agents/Coding/opencode.json
ls -la /mnt/c/Users/Ronald/Desktop/Agents/Coding/.opencode/agents/*.md

# Check shared config location
ls -la /mnt/c/Users/Ronald/Desktop/Repos/coding-agent/opencode.json
ls -la /mnt/c/Users/Ronald/Desktop/Repos/coding-agent/.opencode/agents/*.md

# Check initialized repo has symlinks
cd /mnt/c/Users/Ronald/Desktop/Repos/rat-racer
ls -la .opencode-config.json
ls -la .opencode/agents/planner.md  # Should be a symlink that reads correctly
```

## ✅ Next Steps After Setup

1. **Start OpenCode**: Run `opencode` from the repository directory
2. **Interact with planner**: The default entry point, will engage PM if needed
3. **Review plan files**: Check `.opencode/state/<TASK>-plan.md` after planning phase
4. **Monitor cycles**: Orchestrator runs up to 3 cycles through coder→reviewer→security→tester

## ✅ Files Created/Modified in This Session

- `/mnt/c/Users/Ronald/Desktop/Agents/Coding/init-opencode` - Setup script (created)
- `/mnt/c/Users/Ronald/Desktop/Repos/init-opencode` - Setup script (updated with absolute paths)
- `/mnt/c/Users/Ronald/Desktop/Repos/coding-agent/*` - Synced with latest agent definitions

## ✅ Verification Test

Run these commands to verify everything is working:

```bash
# 1. Verify config can be read
cat /mnt/c/Users/Ronald/Desktop/Repos/rat-racer/.opencode-config.json | head -3

# 2. Verify agents can be read  
cat /mnt/c/Users/Ronald/Desktop/Repos/rat-racer/.opencode/agents/planner.md | head -3

# 3. Verify state directory exists
ls -la /mnt/c/Users/Ronald/Desktop/Repos/rat-racer/.opencode/state/

# 4. Test OpenCode launches
cd /mnt/c/Users/Ronald/Desktop/Repos/rat-racer && opencode &
```

All tests pass ✅
