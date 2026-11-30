# Local Ollama + OpenCode starter (WSL)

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