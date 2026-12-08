# Local ollama agent

## Ollama 

Install Ollama locally:

```sh
mkdir -p ~/.local/ollama
cd ~/.local/ollama
curl -L https://github.com/ollama/ollama/releases/latest/download/ollama-linux-amd64.tar.zst | tar --zstd -x
echo 'export PATH="$HOME/.local/ollama/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

In a `screen`, configure the environment and launch Ollama:

```sh
export OLLAMA_FLASH_ATTENTION=1
export OLLAMA_KV_CACHE_TYPE=q8_0
export OLLAMA_CONTEXT_LENGTH=262144
export CUDA_DEVICE_ORDER=PCI_BUS_ID
export CUDA_VISIBLE_DEVICES=3
export OLLAMA_VULKAN=0
export OLLAMA_NUM_PARALLEL=1
ollama serve
```

A model can then be installed:

```sh
ollama pull qwen3.8:27b-q4_K_M
ollama pull qwen4:35b-a3b-q4_K_M
ollama ls
```

## OpenCode

Install OpenCode locally:

```sh
curl -fsSL https://opencode.ai/v2/install | bash
grep -qxF 'export PATH="$HOME/.opencode/bin:$PATH"' ~/.bashrc || echo 'export PATH="$HOME/.opencode/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
opencode --version
```

Configure it with the model, and proper permissions:

```sh
cat > ~/.config/opencode/opencode.json <<'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen4",
  "providers": {
    "ollama": {
      "name": "Ollama (local)",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "qwen3.8": {
          "modelID": "qwen3.8:27b-q4_K_M",
          "name": "Local Qwen3.8"
        },
        "qwen4": {
          "modelID": "qwen4:35b-a3b-q4_K_M",
          "name": "Local Qwen4"
        }
      }
    }
  },
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },

    { "action": "shell", "resource": "ls *", "effect": "allow" },
    { "action": "shell", "resource": "cat *", "effect": "allow" },
    { "action": "shell", "resource": "head *", "effect": "allow" },
    { "action": "shell", "resource": "tail *", "effect": "allow" },
    { "action": "shell", "resource": "wc *", "effect": "allow" },
    { "action": "shell", "resource": "grep *", "effect": "allow" },
    { "action": "shell", "resource": "pip list *", "effect": "allow" },
    { "action": "shell", "resource": "pip show *", "effect": "allow" },
    { "action": "shell", "resource": "conda list *", "effect": "allow" },

    { "action": "shell", "resource": "find *", "effect": "allow" },
    { "action": "shell", "resource": "find *-delete*", "effect": "ask" },
    { "action": "shell", "resource": "find *-exec*", "effect": "ask" },
    { "action": "shell", "resource": "find *-ok*", "effect": "ask" },
    { "action": "shell", "resource": "find *-fprint*", "effect": "ask" },
    { "action": "shell", "resource": "find *-fls*", "effect": "ask" },

    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git log *", "effect": "allow" },
    { "action": "shell", "resource": "git show *", "effect": "allow" },
    { "action": "shell", "resource": "git check-ignore *", "effect": "allow" },
    { "action": "shell", "resource": "git blame *", "effect": "allow" },
    { "action": "shell", "resource": "git ls-files *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *--output*", "effect": "ask" },
    { "action": "shell", "resource": "git log *--output*", "effect": "ask" },
    { "action": "shell", "resource": "git show *--output*", "effect": "ask" },

    { "action": "shell", "resource": "git add *", "effect": "deny" },
    { "action": "shell", "resource": "git commit *", "effect": "deny" },
    { "action": "shell", "resource": "git push *", "effect": "deny" },
    { "action": "shell", "resource": "git pull *", "effect": "deny" },
    { "action": "shell", "resource": "git fetch *", "effect": "deny" },
    { "action": "shell", "resource": "git merge *", "effect": "deny" },
    { "action": "shell", "resource": "git rebase *", "effect": "deny" },
    { "action": "shell", "resource": "git revert *", "effect": "deny" },
    { "action": "shell", "resource": "git reset *", "effect": "deny" },
    { "action": "shell", "resource": "git checkout *", "effect": "deny" },
    { "action": "shell", "resource": "git switch *", "effect": "deny" },
    { "action": "shell", "resource": "git restore *", "effect": "deny" },
    { "action": "shell", "resource": "git stash *", "effect": "deny" },
    { "action": "shell", "resource": "git tag *", "effect": "deny" },
    { "action": "shell", "resource": "git branch *", "effect": "deny" },
    { "action": "shell", "resource": "git config *", "effect": "deny" },
    { "action": "shell", "resource": "git clean *", "effect": "deny" },
    { "action": "shell", "resource": "git rm *", "effect": "deny" },
    { "action": "shell", "resource": "git mv *", "effect": "deny" },
    { "action": "shell", "resource": "git cherry-pick *", "effect": "deny" },
    { "action": "shell", "resource": "git apply *", "effect": "deny" },

    { "action": "shell", "resource": "scp *", "effect": "deny" },
    { "action": "shell", "resource": "sftp *", "effect": "deny" },

    { "action": "edit", "resource": "*", "effect": "ask" },
    { "action": "edit", "resource": "*.py", "effect": "allow" },
    { "action": "edit", "resource": "data/*", "effect": "deny" },
    { "action": "edit", "resource": "results/*", "effect": "deny" },

    { "action": "webfetch", "resource": "*", "effect": "deny" },
    { "action": "websearch", "resource": "*", "effect": "deny" },

    { "action": "external_directory", "resource": "*", "effect": "ask" }
  ]
}
EOF
```

Set-up the instructions:

```sh
cat > ~/.config/opencode/AGENTS.md <<'EOF'
# Rules

## Control & safety
- Git: read-only commands are allowed (e.g. `git status`, `git diff`, `git log`, `git show`, `git check-ignore`), as is cloning a repo in your sandbox folder. Any other git command only if explicitly asked to.
- **NEVER** run a git command that modifies anything (add, commit, push, pull, fetch, merge, rebase, revert, reset, checkout, switch, stash, tag, branch creation/deletion, config, etc.). There is no exception for these commands.
- **NEVER** delete or overwrite data (raw files, results, pipeline outputs) without explicit approval.
- Do not launch heavy jobs (long computations, cluster submissions, large downloads) without approval.
- Do not install packages or modify environments (conda, pip, R) without asking.
- **NEVER** send data to external services. This is especially critical for sensitive data.

## Discuss first
- Before launching anything, we need to chat. You can start working only when I give you a go, before that, we need a strategic discussion.
- If a request is ambiguous, ask rather than guess.
- If you disagree or see a better approach, say so instead of silently executing.
- Once I give the go, stay within the agreed scope. If you notice something else along the way, report it, don't fix it on your own.

## Keep it simple
- Keep things simple. Do not write "helper" functions called a single time, crazy amounts of comments etc. A light, self-explanatory code is always better than a Rube Goldberg machine.
- Edit existing code rather than creating new files.
- Do not refactor what wasn't asked.
- Follow the existing code style and conventions.
- No defensive error handling for cases that can't happen.
- Prefer standard domain libraries (pandas, numpy, etc.) over home-made code.

## Communication
- Be honest about what was tested or verified, and what wasn't.
- Keep answers short and to the point.
EOF
```

## VSCode

For consistency, prevent VSCode from sending the code to external parties.
In `Preferences: Open User Settings (JSON)`:

```json
"chat.disableAIFeatures": true,
```
