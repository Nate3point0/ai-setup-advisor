---
name: ai-setup-advisor
description: >
  Terminal-first guide to building a local AI stack on macOS — Ollama, model
  curation, and CLI workflows. No GUI required. Covers Apple Silicon optimization,
  model selection for coding vs creative tasks, and automation wiring. Free
  resource; optional upgrade path to the full HULKCLAW ecosystem.

  Activate when the user says: "set up Ollama", "local AI stack", "run models
  locally", "Mac AI setup", "terminal AI", "which model should I download",
  "Ollama setup guide", or any variant of local LLM setup on macOS.
---

# ai-setup-advisor

A zero-GUI guide to running local LLMs on Apple Silicon. Optimized for the
M4 Pro 24GB configuration, but works on any M-series Mac with 16GB+ RAM.

---

## Invoke

```
/ai-setup-advisor [install|models|workflow|troubleshoot]
```

---

## Quick Start — 10 Minutes to First Inference

### Step 1: Install Ollama

```bash
# One-line install (official)
curl -fsSL https://ollama.com/install.sh | sh

# Verify
ollama --version
# Expected: ollama version 0.x.x
```

### Step 2: Pull Your First Model

```bash
# General-purpose, fast, 4.7GB — best first model
ollama pull llama3.1

# Coding-specialized, 8.5GB — better than GPT-4 at boilerplate
ollama pull codellama

# Creative writing, 4.1GB — narrative and dialogue
ollama pull mistral
```

### Step 3: Run It

```bash
# Interactive chat
ollama run llama3.1

# Single prompt (scriptable)
ollama run llama3.1 "Summarize this: $(cat article.txt)"

# API mode (for integrations)
ollama serve
# Endpoint: http://localhost:11434
```

---

## Model Selection Matrix

| Use Case | Model | Size | RAM Needed | Speed | Quality |
|----------|-------|------|------------|-------|---------|
| Daily driver / mixed tasks | llama3.1 | 4.7GB | 6GB | Fast | ★★★★☆ |
| Code generation / review | codellama | 8.5GB | 10GB | Medium | ★★★★★ |
| Creative writing / scripts | mistral | 4.1GB | 5GB | Fast | ★★★★☆ |
| Long context / RAG | mixtral | 26GB | 32GB | Slow | ★★★★★ |
| Lightweight / older Mac | phi3 | 2.3GB | 3GB | Very Fast | ★★★☆☆ |

**Rule:** Start with llama3.1. Add codellama when you do more coding than chatting.

---

## Apple Silicon Optimization

### Memory Pressure Management

```bash
# Check current memory pressure
memory_pressure

# If yellow/red, unload unused models
ollama rm <model-name>

# Keep only 2 models loaded on 24GB systems
# 3+ models = swap thrashing = 10x slower inference
```

### Thermal Throttling Awareness

- Sustained load on M4 Pro: fans spin up after ~5 min
- Batch jobs: break into chunks, let CPU cool between runs
- External monitor + inference: GPU split reduces throughput ~15%

### Quantization Guide

```bash
# Default is q4_0 (4-bit, balanced)
# For higher quality on 24GB:
ollama pull llama3.1:8b-text-q5_K_M

# For older Macs with 8GB:
ollama pull llama3.1:8b-text-q2_K
```

| Quant | Size | Quality Loss | Use When |
|-------|------|--------------|----------|
| q2_K | -50% | Noticeable | 8GB RAM |
| q4_0 | Baseline | Minimal | Default |
| q5_K_M | +25% | None detectable | 24GB+ RAM |
| q8_0 | +100% | None | 32GB+ RAM |

---

## Terminal-First Workflow

### Chat with History

```bash
# Persistent session file
ollama run llama3.1 --verbose > chatlog.txt 2>&1

# Or use a wrapper script
#!/bin/bash
MODEL=${1:-llama3.1}
ollama run "$MODEL" --format json | tee "session-$(date +%s).json"
```

### Batch Processing

```bash
# Process a directory of files
for f in articles/*.txt; do
  ollama run llama3.1 "Summarize: $(cat "$f")" > "summaries/$(basename "$f")"
done
```

### API Integration (No GUI)

```bash
# Start server in background
ollama serve &

# Curl test
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.1",
  "prompt": "Why is the sky blue?"
}'

# Python script
python3 -c "
import requests, json
r = requests.post('http://localhost:11434/api/generate', json={
  'model': 'llama3.1',
  'prompt': 'Hello world'
}, stream=True)
for line in r.iter_lines():
    if line: print(json.loads(line)['response'], end='')
"
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Error: could not connect` | Ollama not running | `ollama serve` or `launchctl start com.ollama.ollama` |
| First token slow (10s+) | Model loading into RAM | Normal for first run; subsequent runs cached |
| Output gibberish | Wrong quantization for your RAM | Drop to q4_0 or q2_K |
| "Context length exceeded" | Input + output > model context | Split input, summarize in chunks, or use mixtral |
| High CPU, no GPU usage | Running Intel binary on Apple Silicon | Reinstall: `brew uninstall ollama && curl -fsSL ... | sh` |
| Slow after macOS update | Metal shaders rebuilt | First inference post-update is slow; cache rebuilds |

---

## Upgrade Path

This skill covers the foundation. For the full production stack:

- **HULKCLAW Ecosystem** — Multi-machine mesh (M4 Pro + Mac Mini), Tailscale
  networking, automated model rotation, and MCP integrations
- **hulk-postiz** — Social scheduling pipeline with local model-generated content
- **hulk-music-factory** — AI audio generation and stem separation

---

## Agent Decision Tree

```
User: "How do I run AI locally?"

1. Determine Mac model + RAM
2. Recommend base model (llama3.1 default)
3. Output install commands
4. Suggest second model based on use case
5. Provide API snippet for their integration needs
6. Flag upgrade path if they outgrow single-machine setup
```
