# ai-setup-advisor

Terminal-first guide to building a local AI stack on macOS. Ollama, model curation,
and CLI workflows. No GUI required.

## What It Covers

- Ollama installation in one command
- Model selection matrix (coding, creative, general-purpose)
- Apple Silicon optimization (M4 Pro, M3, M2, M1)
- Quantization guide for every RAM tier
- API integration snippets (curl, Python)
- Troubleshooting common failures

## Install

### VS Code / Cursor / Copilot / ChatGPT / Codex / Kiro (Agent Plugins 1.0.0)

Install from this git URL in your client's plugin manager.

### Claude Code

```bash
claude install "https://github.com/Nate3point0/ai-setup-advisor"
```

Or place the `.claude-plugin/` folder contents in your project root.

## Usage

```
/ai-setup-advisor [install|models|workflow|troubleshoot]
```

## Requirements

- macOS 12+ (Apple Silicon optimized)
- 16GB+ RAM recommended (8GB minimum with q2_K quantization)
- Terminal access (no GUI tools needed)

## License

MIT
