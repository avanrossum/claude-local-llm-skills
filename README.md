# Claude Local LLM Skills

Offload boilerplate, summarization, and simple analysis tasks from Claude to a local or remote LLM — saving Claude tokens for the work that actually needs frontier-level reasoning.

These skills are designed to work with [LM Studio](https://lmstudio.ai) serving a model via its OpenAI-compatible API, but will work with any endpoint that speaks the `/v1/chat/completions` format (Ollama, vLLM, llama.cpp, etc.).

## Skills

| Skill | Command | What It Does |
|-------|---------|-------------|
| **Summarize** | `/summarize <path>` | Summarize a file or set of files — pre-digest large files before deeper Claude analysis |
| **Review** | `/review <path or "staged">` | First-pass code review — catches obvious bugs, style issues, missing error handling |
| **Explain** | `/explain <path:function>` | Explain what code does in plain language — quick context during onboarding |
| **Draft Tests** | `/draft-tests <path>` | Generate test boilerplate — scaffolds tests for functions/classes |
| **Draft Commit** | `/draft-commit-msg` | Draft a conventional commit message from staged changes |

All skills gracefully fall back to Claude if the local LLM is unreachable.

## Setup

### 1. Install the Plugin

```bash
claude plugin add /path/to/claude-local-llm-skills
```

Or clone and add:

```bash
git clone https://github.com/avanrossum/claude-local-llm-skills.git
claude plugin add ./claude-local-llm-skills
```

### 2. Set Up LM Studio

1. Install [LM Studio](https://lmstudio.ai)
2. Download a model (recommended: `qwen/qwen3.5-35b-a3b` or similar 30B+ model for reliable output)
3. Start the local server in LM Studio (Developer tab → Start Server)
4. Note the port (default: `1234`)

For remote hosting, set up LM Studio on a server machine and expose the port via SSH tunnel, Tailscale, Cloudflare Tunnel, etc.

### 3. Configure Authentication

The skills pull the bearer token from **macOS Keychain** by default. Store your token once:

```bash
security add-generic-password -a "$USER" -s "lm-studio-token" -w "your-api-token-here"
```

The token is automatically retrieved on each skill invocation — no plaintext files, no shell profile entries.

**Alternative:** Set the `LLM_API_TOKEN` environment variable directly:

```bash
export LLM_API_TOKEN="your-api-token-here"
```

If you're running LM Studio locally without authentication, no token is needed.

### 4. Configure Endpoint (Optional)

By default, skills point at `https://lm.mipyip.com`. Override with environment variables:

```bash
# Custom endpoint
export LLM_BASE_URL="http://localhost:1234"

# Custom model
export LLM_MODEL="your-model-name"
```

For local LM Studio (no auth, default port):

```bash
export LLM_BASE_URL="http://localhost:1234"
```

## How It Saves Tokens

| Scenario | Without Skills | With Skills |
|----------|---------------|-------------|
| "What does this 500-line file do?" | Claude reads 500 lines (~2k tokens) | Local model summarizes → Claude reads 10 lines (~50 tokens) |
| Quick code review of a diff | Claude reads + analyzes diff | Local model flags obvious issues → Claude only if escalated |
| "Generate tests for this module" | Claude writes all tests (~1k+ tokens output) | Local model drafts boilerplate → Claude refines if needed |
| Commit message for 5 changed files | Claude reads all diffs | Local model drafts message → Claude only if user wants edits |

The key insight: **most of these tasks don't need frontier reasoning**. A 35B model handles them well, and the cost is zero API tokens.

## Requirements

- macOS (for Keychain integration) — or set `LLM_API_TOKEN` manually on other platforms
- An OpenAI-compatible LLM endpoint (LM Studio, Ollama, vLLM, etc.)
- A model with at least 8k context window (16k+ recommended)

## License

MIT
