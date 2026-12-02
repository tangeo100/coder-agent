# Coding Agent Starter & Shared Configuration Repo (Git-Tracked)

This repository contains your **OpenCode agent configuration** with version-controlled settings, workflows, and documentation. It's designed to be the single source of truth for all OpenCode agent configurations across your projects.

## 📍 Official Location

**Primary location:** `/mnt/c/Users/Ronald/Desktop/Agents/Coding/`

This is the canonical home for all agent configuration files. All other locations (like `~/coding-agent/`) are symlinks or copies pointing back here.

## Quick Start

1. **Use existing repo**: Already in `/mnt/c/Users/Ronald/Desktop/Agents/Coding/`
2. **Make changes to**: `opencode.json`, `.opencode/agents/*.md`, and `README.md`
3. **Commit changes locally**:
   ```bash
   git add -A
   git commit -m "Describe your agent workflow change"
   git push origin main
   ```
4. **Deploy to shared location** (if needed):
   ```bash
   mkdir -p ~/coding-agent && cp opencode.json ~/coding-agent/ && cp -r .opencode/agents/* ~/coding-agent/.opencode/agents/
   ```

## 💻 Installing for Users Who Download This Repo

If you've cloned this repo to your local machine, run the init script to set up symlinks:

```bash
cd /path/to/coding-agent-repo
cp init-opencode /desired/location/
ln -sf /mnt/c/Users/Ronald/Desktop/Agents/Coding/opencode.json ~/coding-agent/opencode.json  # Optional runtime location
# Or just use the init script directly from your projects
```

Then in any project directory:

```bash
cd /path/to/your/project
init-opencode    # Create symlinks to agent configuration
opencode         # Start OpenCode session
```

### For Non-Windows Machines or Different Paths

If you're on a different machine or want a different path structure, edit the `init-opencode` script:

1. Copy it to your desired location (e.g., `~/bin/init-opencode`, `/usr/local/bin/`, or your project root)
2. Edit line 8 to set your official agent repo path:
   ```bash
   CONFIG_DIR="/mnt/c/Users/Ronald/Desktop/Agents/Coding"  # Change to your path
   ```
3. Make it executable and use it from any project

## 🚀 Installation & Usage

### Installing for Local Use

If you've downloaded/cloned this repo to your local machine:

1. **Copy init script to accessible location**:
   ```bash
   cp /path/to/coding-agent/init-opencode ~/bin/
   chmod +x ~/bin/init-opencode
   ```

2. **Or copy directly to project root** (recommended):
   ```bash
   cp /path/to/coding-agent/init-opencode .
   ./init-opencode  # Create symlinks in current project
   opencode          # Start OpenCode
   ```

3. **Add to your system PATH**:
   - Linux: `cp init-opencode ~/.local/bin/` or `/usr/local/bin/`
   - Add to your shell rc file if you want it globally available

### Running Init Script

From any project directory:

```bash
cd /path/to/your/project
init-opencode      # Creates symlinks to agent config
opencode           # Start OpenCode session
```

### For Different Machines or Custom Paths

If you need a different path for the agent configuration repo:

1. Edit the `init-opencode` script and change this line (line 8):
   ```bash
   AGENT_REPO="/mnt/c/Users/Ronald/Desktop/Agents/Coding"  # Change to your path
   ```

2. Save and use from anywhere:
   ```bash
   ./init-opencode
   opencode
   ```

### Verifying Setup

After running init script, you should see:

```
📍 Current directory: /path/to/your/project
📂 Agent configuration repo: /mnt/c/Users/Ronald/Desktop/Agents/Coding

🔗 Creating .opencode-config.json symlink...

   ✓ Created pm.md symlink
   ✓ Created planner.md symlink
   ✓ Created orchestrator.md symlink
   ... (all agents linked)

✅ Agent configuration initialized in /path/to/your/project
```

Then verify with:

```bash
cat .opencode-config.json | grep default_agent  # Should show: "orchestrator"
ls -la .opencode/agents/orchestrator.md         # Should show symlink
```

### Development Flow
- **Main branch**: Stable, production-ready agent configuration
- **Changes made in git-tracked repo first** (for version control and review)
- **Once approved**, configurations are copied to `~/coding-agent/` (shared runtime location)

### Rollback Process
If changes need reverting:
```bash
# In your coding repo
git checkout main && git pull

# Reset shared config from git repo
rm -rf ~/coding-agent/*  # Or selectively remove files
cp opencode.json ~/coding-agent/
mkdir -p ~/.opencode/.opencode/agents && cp .opencode/agents/*.md ~/.opencode/.opencode/agents/
```

### Version Control Best Practices
- Commit agent configuration changes with clear, descriptive messages
- Test locally before pushing to public repository
- Keep sensitive environment-specific settings in separate files or exclude from repo
- Use `.gitignore` to prevent accidental commits of runtime state

## Agent Architecture

The coding agent system uses a multi-agent workflow with the following roles:

This starter configures OpenCode to use the local Ollama model `qwen3.5:9b` and adds eight agents that work together in a product-first, security-conscious workflow with multi-cycle validation:

## Agent Roles

- **pm** (Product Manager): Reads scope files, identifies gaps, compares 2–4 options, clarifies features/project requirements
- **planner**: Explains architecture, proposes implementation paths, writes plans to `.opencode/state/<TASK>-plan.md`
- **orchestrator**: Manages the main workflow loop with max 3 cycles: code → review → security → test
- **coder**: Implements changes based on approved plans
- **security**: Performs security-focused review for OWASP Top 10, auth, crypto, data protection, and threat modeling
- **reviewer**: Reviews code for bugs, regressions, and general quality
- **tester**: Runs tests and reports results
- **default**: Uses the **planner** agent as the default entry point

## Workflow Flow

```
User/request → planner (default) 
              ↓
          asks pm (if requirements unclear)
              ↓
        writes plan to .opencode/state/
              ↓
        calls orchestrator
              ↓
    ┌─────────────────────┐
    │  Coder → Reviewer → │
    │  Security → Tester   │
    │       (3 cycles max) │
    └─────────────────────┘
                    ↓
               Task complete
```

The `orchestrator` runs the coder→reviewer→security→tester cycle up to 3 times. If issues are found, it loops back. Security provides a single approval/block decision before implementation proceeds. After successful completion, orchestrator deletes the plan file and reports "Task completed; plan file deleted".

Run all commands in your **WSL Ubuntu terminal** unless noted.

## Install prerequisites

1. Install the basic tools:

   ```bash
   sudo apt update
   sudo apt install -y curl git unzip zstd
   ```

2. Install or update Ollama and OpenCode inside WSL:

   ```bash
   curl -fsSL https://ollama.com/install.sh | sh
   curl -fsSL https://opencode.ai/install | bash
   ```

   Open a new terminal, then check both:

   ```bash
   which ollama opencode
   ollama --version
   opencode --version
   ```

   Neither path should start with `/mnt/c/`. Node.js is not needed for this install method.

## Set up an AMD GPU

Skip this section if you do not have an AMD GPU.

The Ollama install script may install a **CPU-only** setup on WSL with AMD ([reported issue](https://github.com/ollama/ollama/issues/16551)).

1. Check that your GPU, Windows driver, Ubuntu version and ROCm version are a supported combination: [ROCDXG compatibility matrix](https://github.com/ROCm/librocdxg).
2. Install the matching AMD driver on **Windows**.
3. Install ROCm and ROCDXG in WSL using [AMD's install guide](https://rocm.docs.amd.com/en/docs-10.0.0/install/rocm.html). Select your hardware and OS. Check [Ollama's GPU requirements](https://docs.ollama.com/gpu) when choosing a ROCm version; its docs list ROCm v7 for Linux. The linked AMD page is for ROCm 10.0.0, and I have not verified that version with Ollama. Older guides may use a different WSL setup, so do not mix their steps.
4. Check that ROCm can see your GPU:

   ```bash
   rocminfo | grep -i -E "gfx|marketing"
   ```

   If `rocminfo` is missing or does not show your GPU, fix this before continuing. It may be installed under `/opt/rocm*/bin/`.

5. Add Ollama's ROCm files. This assumes `which ollama` shows `/usr/local/bin/ollama`:

   ```bash
   curl -fsSL https://ollama.com/download/ollama-linux-amd64-rocm.tar.zst \
     | sudo tar --zstd -x -C /usr/local
   ```

   Repeat this after Ollama updates so the two versions match.

## Configure and start Ollama

With systemd:

```bash
sudo systemctl edit ollama
```

Add this where the editor comments tell you to put overrides:

```ini
[Service]
Environment="OLLAMA_CONTEXT_LENGTH=65536"
# AMD on WSL only: remove the leading # on the next line
# Environment="HSA_ENABLE_DXG_DETECTION=1"
```

Then restart:

```bash
sudo systemctl restart ollama
systemctl status ollama --no-pager
```

Without systemd, run one of these in a separate terminal and leave it open:

```bash
# AMD
HSA_ENABLE_DXG_DETECTION=1 OLLAMA_CONTEXT_LENGTH=65536 ollama serve

# Other hardware
OLLAMA_CONTEXT_LENGTH=65536 ollama serve
```

Ollama recommends at least 64,000 tokens for coding tools.

## Download and verify the model

```bash
ollama pull qwen3.5:9b
ollama run qwen3.5:9b
```

Send a short prompt. While the model is still loaded, run this in a second WSL terminal:

```bash
ollama ps
```

- `CONTEXT` should be about 65536.
- `PROCESSOR` should ideally show `100% GPU`. A CPU/GPU split means part of the model did not fit on the GPU, which can be much slower.
- If it shows `100% CPU` on AMD, revisit the AMD setup. With systemd, check the logs:

  ```bash
  journalctl -u ollama --no-pager -n 100
  ```

Type `/bye` to exit the model chat.

## Apply this starter to a repository

Keep your repository in the WSL filesystem, such as `~/projects/your-repo`, for better file performance.

From the repository root, check Git first:

```bash
git status
```

If you have changes you want to checkpoint, review them for secrets and unwanted files, then commit **before** extracting the starter:

```bash
git add -A
git status
git commit -m "Checkpoint before adding local agent setup"
```

Preview the zip, replacing the example path:

```bash
unzip -l /mnt/c/Users/<WindowsUser>/Downloads/<starter>.zip
```

Then extract it without overwriting existing files:

```bash
unzip -n /mnt/c/Users/<WindowsUser>/Downloads/<starter>.zip -d .
```

The result should include:

```text
your-repo/
  opencode.json
  .opencode/
    agents/
      pm.md
      planner.md
      coder.md
      orchestrator.md
      security.md
      reviewer.md
      tester.md
```

If the zip adds an extra top-level folder, move its contents to the repository root. `unzip -n` skips existing files, so merge any skipped settings by hand. If the zip contains its own `README.md`, it will not replace an existing one.

Check any Windows paths or PowerShell commands in `opencode.json` and the agent files, and change them for Linux.

## Start OpenCode

From the repository root:

```bash
ollama launch opencode --model qwen3.5:9b
```

Or, if `opencode.json` has your Ollama provider and model configured:

```bash
opencode
```

In OpenCode, use the build agent. For new features: ask **pm** for product design input first. Before coding: ask **planner** to create ONE plan (no iterative bounces). Planner calls orchestrator immediately after writing the plan. Orchestrator runs coder→reviewer→security→tester loop with cycle limits. Security provides a single approval/block decision (≤80 words) before implementation starts. After successful completion, orchestrator deletes the plan file and reports "Task completed; plan file deleted".

## Use VS Code

Install Microsoft's **WSL** extension in VS Code. From the repository root:

```bash
code .
```

Check that the bottom-left corner shows **WSL**. Run OpenCode in the integrated terminal. The OpenCode extension should install itself; if it does not, install it from the Extensions view in the WSL window.

## Alternative model

To try Gemma 4 12B:

```bash
ollama pull gemma4:12b
ollama launch opencode --model gemma4:12b
```

If you start with plain `opencode`, change the `model` value in `opencode.json` to `ollama/gemma4:12b` and restart OpenCode. Make sure the provider's model list includes it.

Compare both models on the same real repository task, starting from the same commit. Do not load both concurrently on a 16GB GPU unless you have measured sufficient free VRAM. To unload one:

```bash
ollama stop qwen3.5:9b
```

## Privacy

With a local model, inference runs in Ollama on your machine. OpenCode, extensions or tools may still use the network.

For strict offline operation after downloads are complete:

- Disable web search/fetch, session sharing and remote MCP servers.
- Do not use cloud models or remote model providers.
- Disable Ollama cloud features by adding `Environment="OLLAMA_NO_CLOUD=1"` under `[Service]`, then restart Ollama. Without systemd, set `OLLAMA_NO_CLOUD=1` before `ollama serve`.
- Review shell commands before approval, since they can access the network.
- These settings do not guarantee network isolation. Block outbound traffic if you need that guarantee.

Keep Ollama bound to localhost and do not expose port 11434 to your LAN. Check the listening address with:

```bash
ss -ltn | grep 11434
```

By default, expect `127.0.0.1:11434`.

## Shared Configuration Setup (No Duplication)

Instead of copying agent configuration to every repository, use the shared config approach:

### Quick Start for Any Repository

1. **Create your repositories directory** (if you don't have one):
   ```bash
   mkdir -p ~/Repos
   ```

2. **Set up shared agent config once** (run this once in your WSL terminal):
   ```bash
   mkdir -p ~/Repos/coding-agent/.opencode/agents
   # Place your opencode.json configuration here
   cp /path/to/opencode.json ~/Repos/coding-agent/
   # Copy agent .md files to shared location
   cp -r /path/to/agents/*.md ~/Repos/coding-agent/.opencode/agents/
   ```

3. **Create init script** for automatic setup in each repo:
   ```bash
   cat > ~/Repos/init-opencode << 'EOF'
   #!/bin/bash
   CONFIG_DIR="$(dirname "$(realpath "$0")")/coding-agent"
   cd "$(dirname "$0")"
   ln -sf "../coding-agent/opencode.json" .opencode-config.json 2>/dev/null || true
   mkdir -p .opencode/agents && ln -sf "../coding-agent/.opencode/agents/*" .opencode/agents/ 2>/dev/null || true
   echo "✅ Coding agent configured in $(pwd). Run: opencode"
   EOF
   chmod +x ~/Repos/init-opencode
   ```

4. **In any repository**, run:
   ```bash
   cd /path/to/your/repo
   ../init-opencode
   opencode
   ```

This approach keeps all agent definitions in one location and uses symlinks, avoiding duplication across repositories.

### Using the Init Script

The `init-opencode` script handles all of the following automatically:

- Creates `.opencode-config.json` symlink to shared configuration
- Creates `.opencode/agents/` directory with symlinks to agent definitions
- Provides clear status messages when complete
- Reconfigures cleanly if paths change or files are updated

### Switching Between Repositories

To work on different repositories, simply:

```bash
cd ~/Repos/your-repo
../init-opencode
opencode
```

Or use an absolute path to the init script:

```bash
~/Repos/init-opencode
```

## Security Best Practices for Public Repositories

When publishing agent setup or configuration publicly, follow these guidelines:

### What NOT to Include in Public Codebases

- **Model keys or API tokens**: Never commit authentication credentials
- **Specific deployment paths**: Don't expose internal network topology
- **Sensitive system configurations**: Remove any production-specific settings
- **Internal IP addresses or hostnames**: Use generic references instead

### Safe Configuration Elements for Documentation

The following are safe to document:

- Agent role descriptions and workflows (e.g., "planner writes architecture plans")
- General workflow diagrams showing agent interactions
- Permission policy categories (e.g., "websearch requires approval")
- Model names used for demonstration (e.g., `qwen3.5:9b`)
- Security principles and isolation guidelines

### Local Development vs Public Distribution

Keep your actual `opencode.json` with custom settings in a private location if it contains sensitive configurations. For public repositories, provide documentation and templates that users can customize locally without exposing their specific environment.

Example:
```bash
# Keep personal config private
cd ~/coding-agent
git add -A
git commit -m "Private agent configuration"

# Create sanitized template for public distribution
cp opencode.json README.md TEMPLATE.opencode.json
# Remove or genericize sensitive paths before publishing
```

## Summary: Setting Up a Local Coding Agent Workflow

### Essential Components

1. **Ollama** with local model (e.g., `qwen3.5:9b`):
   - Runs inference on your machine
   - Configurable for CPU or GPU acceleration
   - Supports context length up to 65,536 tokens

2. **OpenCode framework**:
   - Multi-agent orchestration system
   - Sandbox isolation for file operations
   - Built-in security permissions (websearch requires approval)

3. **Agent definitions** (`.md` files):
   - `pm.md`: Product manager - requirements analysis
   - `planner.md`: Architecture and implementation planning
   - `orchestrator.md`: Workflow loop management
   - `coder.md`: Code implementation
   - `reviewer.md`: Bug checking and quality review
   - `security.md`: OWASP Top 10, auth, crypto checks
   - `tester.md`: Test execution and reporting

### Minimal Setup Commands

```bash
# Prerequisites
sudo apt update && sudo apt install -y curl git unzip zstd

# Install Ollama and OpenCode
curl -fsSL https://ollama.com/install.sh | sh
curl -fsSL https://opencode.ai/install | bash

# Pull model (or use alternative models)
ollama pull qwen3.5:9b

# Navigate to repo and initialize
cd /path/to/repo
../init-opencode
opencode
```

### Workflow Flow

```
User request → planner (default entry point)
                 ↓
           pm clarifies requirements (if needed)
                 ↓
         planner writes plan to .opencode/state/
                 ↓
              calls orchestrator
                 ↓
   ┌─────────────────────────────┐
   │ Coder → Reviewer →          │
   │ Security → Tester (3× loop) │
   └─────────────────────────────┘
                     ↓
                Task complete
```

### Key Benefits of Shared Configuration

- **Zero duplication**: All agent definitions in one location
- **Easy updates**: Update shared config once, applies to all repos
- **Minimal overhead**: Uses lightweight symlinks
- **Clean separation**: Personal configs separate from templates
- **Portability**: Move `~/Repos/coding-agent/` anywhere and init scripts adapt

## Alternative Models

See the original README for information about using alternative models like Gemma 4 or other available LLMs.

## Git vs. Shared Config Locations

### Git-Tracked Repository (This Repo)
- **Location**: `/mnt/c/Users/Ronald/Desktop/Agents/Coding/`
- **Purpose**: Version-controlled agent configuration with your learnings and documentation
- **Files tracked**: `opencode.json`, `.opencode/agents/*.md`, `README.md`
- **Never commit**: `.opencode/state/*`, generated files, or runtime configs

### Shared Runtime Configuration (`~/coding-agent/`)
- **Location**: Your home directory (e.g., `~/coding-agent/`)
- **Purpose**: Symlink source for all your repositories' agent configurations
- **Sync from git repo** after making and committing changes here

### Copy Workflow (When You're Ready)
After committing changes to this repo:
```bash
# Create shared config directory if it doesn't exist
mkdir -p ~/coding-agent/.opencode/agents

# Copy configuration files
cp /path/to/Coding/opencode.json ~/coding-agent/
cp -r /path/to/Coding/.opencode/agents/*.md ~/coding-agent/.opencode/agents/

# Verify copy
ls -la ~/coding-agent/opencode.json ~/coding-agent/.opencode/agents/
```

### Reverting to Previous Version
If changes need reverting in your local setup:
```bash
# Reset from git repo (safe to do anytime)
rm ~/coding-agent/*  # or selectively remove files
git checkout /path/to/Coding/opencode.json
git checkout /path/to/Coding/.opencode/agents/*.md
# Re-copy from git repo

# Or better: pull latest and re-copy
cd /path/to/Coding
git pull origin main
cp opencode.json ~/coding-agent/  # then copy agents too
```

### Why This Approach?
- **Version control**: Every change is tracked and can be rolled back
- **Safe experimentation**: Test changes locally before copying to runtime location
- **Collaboration-ready**: Public or team members can review proposed changes
- **Rollback protection**: Always pull latest from git to reset shared config

## VS Code Integration (Optional)

Install Microsoft's **WSL** extension in VS Code. From any repository with agent configured:

```bash
code .
```

Check that the bottom-left corner shows **WSL**. Run OpenCode in the integrated terminal. The OpenCode extension should install itself automatically; if it doesn't, install it from the Extensions view in the WSL window.

## License and Attribution

This coding agent setup uses open-source models from Ollama (see [Ollama GitHub](https://github.com/ollama) for licensing details). Agent implementations are documented here for educational purposes—custom agents can be created following similar patterns with appropriate attribution.

For questions or contributions, refer to your local repository's documentation or community channels.