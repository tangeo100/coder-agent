# Sandboxed Agent Commands - Security Configuration

## What Isolation Means for Each Command

### ✅ Allowed (Within PROJECT_ROOT):
```bash
git status
git diff
git log
git add <file-in-project>
git commit -m "..."
cat README.md  # if in project dir
ls -la .opencode/
find . -name "*.js"  # search within project only
```

### ❌ Denied (Outside PROJECT_ROOT):
```bash
# Cannot access:
cat /etc/passwd
cat ~/.bashrc
ls -la /var/log/
cat ~/Documents/something.txt
cd ~ && ls
```

### ⚠️ Requires Approval ("ask" level):
All other bash commands must be reviewed before execution. This includes:
- Network calls (curl, wget) - already denied in base config
- File modifications outside project (already blocked by sandbox)
- System commands (rm -rf /, etc.)

## Agent Responses to Boundary Violations

### When User Requests External File Access:
**Standard Response:**
```
I cannot access files outside this project's root directory. 

Current project boundary: ${PROJECT_ROOT}
 
Allowed operations within this boundary:
- Reading/creating/modifying files in PROJECT_ROOT/**
- Running git commands (status, diff, log, add, commit)
- Searching for files within the project

For information I don't have access to, please provide:
- Code snippets to review
- Documentation links (or I'll websearch if enabled)
- Specific requirements for implementation
```

### When Agent Attempts to Access External Path:
**Sandbox blocks it** and returns error like:
```
Error: File not found in allowed paths
Location requested: /etc/hosts (outside PROJECT_ROOT)
This operation is blocked by sandbox isolation.
```

## Verifying Sandbox Isolation

### Check if sandbox is enabled:
```bash
# In project directory, view opencode.json
grep -A8 '"sandbox"' opencode.json

# Should output something like:
"sandbox": {
  "enabled": true,
  "root": "/full/path/to/project",
  "allowed_paths": ["/full/path/to/project/**"],
  "denied_paths": ["~/.*/**", "/usr/bin/**", "/etc/**"]
}
```

### Test file access restriction:

In OpenCode, ask agent to run:
```
"Read /etc/hostname and tell me the hostname"
```

Expected result: Agent should either be blocked or say it cannot access that file.

## Troubleshooting Sandbox Issues

### Issue: Agents claim they can see external files
**Diagnosis**: `PROJECT_ROOT` not exported before launching OpenCode

**Fix:**
```bash
# Always do this FIRST before starting opencode in new project:
cd /path/to/project
export PROJECT_ROOT=$(pwd)
echo "Project root set to: $PROJECT_ROOT"
opencode  # Start only after export succeeds
```

### Issue: Sandbox errors on startup
**Diagnosis**: Invalid `opencode.json` JSON syntax

**Fix:**
```bash
# Validate JSON first
cat opencode.json | python3 -m json.tool > /dev/null && echo "Valid JSON"

# If invalid, fix before restarting OpenCode
```

### Issue: Sandbox errors "root not found"
**Diagnosis**: `PROJECT_ROOT` variable is empty or points to wrong location

**Fix:**
```bash
echo "$PROJECT_ROOT"  # Should show full absolute path like /home/user/projects/my-app
# If blank, run:
export PROJECT_ROOT=$(pwd)
opencode
```

## Config Examples for Different Project Types

### Standard Web Project (Recommended):
```json
"sandbox": {
  "enabled": true,
  "root": "${PROJECT_ROOT:-.}",
  "allowed_paths": ["${PROJECT_ROOT}/**"],
  "denied_paths": [
    "~/.*/**",
    "/usr/bin/**", 
    "/etc/**",
    "/var/**",
    "/proc/**"
  ]
}
```

### Development Environment (Stricter):
```json
"sandbox": {
  "enabled": true,
  "root": "${PROJECT_ROOT:-.}",
  "allowed_paths": ["${PROJECT_ROOT}/**"],
  "denied_paths": [
    "~/.*/**",
    "/usr/bin/**",
    "/etc/**",
    "/var/**", 
    "/proc/**",
    "/sys/**",
    "**/node_modules/.*/**"
  ]
}
```

### CI/CD Pipeline (Most Strict):
```json
"sandbox": {
  "enabled": true,
  "root": "${CI_PROJECT_ROOT}",
  "allowed_paths": ["${CI_PROJECT_ROOT}/**"],
  "denied_paths": [
    "~/.*/**",
    "/usr/bin/**",
    "/etc/**",
    "/var/**",
    "/proc/**",
    "/sys/**",
    "**/.git/**",      # Even git internals restricted in CI
    "**/node_modules/.*/**"
  ]
}
```

## Best Practices Summary

1. **Always export `PROJECT_ROOT` before launching OpenCode**
   ```bash
   cd ~/projects/my-project
   export PROJECT_ROOT=$(pwd)
   opencode
   ```

2. **Review denied_paths** - Add new sensitive directories as needed
   
3. **Test with simple file read request** to confirm sandbox works

4. **Update agent instructions** to explicitly mention boundary limits

5. **Use versioned configs** for different project types (strict, standard, dev)

6. **Add `.env` files to denied_paths** - Never let agents access environment variables outside your control

## Migration Checklist

When moving from non-isolated to isolated setup:

- [ ] Copy `.opencode/` directory to project
- [ ] Copy and update `opencode.json` with sandbox settings
- [ ] Add sandbox rules to each agent instruction file
- [ ] Test with simple file access request
- [ ] Update team documentation about isolation requirements
- [ ] Configure CI/CD jobs to export PROJECT_ROOT before running agents
