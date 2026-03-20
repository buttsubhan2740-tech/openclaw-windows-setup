# openclaw-windows-setup
Real-world troubleshooting log — setting up OpenClaw AI assistant with Ollama on Windows. 8 issues, 8 fixes. Free local AI on budget hardware.
# 🦞 OpenClaw + Ollama on Windows — Issues & Resolutions

> A real-world troubleshooting log from setting up a **local AI assistant** on a budget Windows PC using OpenClaw, Ollama, and free cloud AI providers.

---

## 🖥️ Hardware Context

| Component | Spec |
|---|---|
| GPU | NVIDIA GTX 1650 Super — 4GB VRAM |
| RAM | 32GB |
| CPU | Xeon 2200 |
| OS | Windows (PowerShell) |
| Node.js | v24.14.0 |
| OpenClaw | 2026.3.2 |
| Ollama | 0.17.7 |

---

## 📋 Issue Log

---

### ❌ Issue #1 — `iwr` Command Not Recognized

**Context:** Attempting to install Ollama using a curl/iwr command from the docs.

**Error:**
```
'iwr' is not recognized as an internal or external command
```

**Root Cause:** Command was run inside CMD (Command Prompt) instead of PowerShell. `iwr` (Invoke-WebRequest) is a PowerShell-only cmdlet.

**Resolution:**
```
Switch terminal from CMD → Windows PowerShell
```

---

### ❌ Issue #2 — npm Install Fails (node-llama-cpp / sharp build error)

**Context:** Running `npm install -g openclaw@latest`

**Error:**
```
npm error code 1
gyp ERR! build error
node-llama-cpp native build failed
```

**Root Cause:** OpenClaw attempts to compile native binaries (node-llama-cpp for local LLM inference, sharp for image processing). These require cmake and build tools. Since Ollama handles local inference externally, these native builds are not needed.

**Resolution:**
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
$env:SHARP_IGNORE_GLOBAL_LIBVIPS=1
npm cache clean --force
npm install -g cmake-js
npm install -g openclaw@latest --ignore-scripts
```

The `--ignore-scripts` flag skips all post-install build steps, which are unnecessary when using Ollama as the inference backend.

---

### ❌ Issue #3 — `openclaw restart` Not Recognized

**Context:** Trying to restart the OpenClaw gateway after config changes.

**Error:**
```
Unknown command: restart
```

**Root Cause:** `restart` is not a valid OpenClaw CLI command in this version.

**Resolution:**
```powershell
openclaw stop
openclaw gateway start
```

---

### ❌ Issue #4 — Ollama API Key Auth Error

**Context:** OpenClaw couldn't authenticate with local Ollama instance.

**Error:**
```
No auth configured for provider "ollama". The agent may fail until credentials are added.
```

**Root Cause:** OpenClaw expects an auth profile for every provider — even Ollama, which technically requires no real API key. The auth-profiles.json file was missing.

**Resolution:**
```powershell
New-Item -Path "$env:USERPROFILE\.openclaw\agents\main\agent" -ItemType Directory -Force
Set-Content -Path "$env:USERPROFILE\.openclaw\agents\main\agent\auth-profiles.json" -Value '{"ollama":{"apiKey":"ollama"}}'
```

Set a placeholder `"ollama"` string as the API key — Ollama accepts any value.

---

### ❌ Issue #5 — Config Validation Error (`agents.defaults.model`)

**Context:** After manually editing `openclaw.json`, gateway refused to start.

**Error:**
```
Config invalid: agents.defaults.model — unexpected field maxTokens
```

**Root Cause:** `maxTokens` was placed inside the `model` object instead of at the agent level — a schema mismatch.

**Resolution:**
```powershell
openclaw doctor --fix
```

Also manually removed `maxTokens` from inside the `model` object and set it at the agent defaults level. Running `openclaw doctor --fix` auto-migrated broken config keys.

---

### ❌ Issue #6 — OpenRouter 402 Payment Required

**Context:** OpenClaw successfully connected to OpenRouter but model calls failed.

**Error:**
```
402: Insufficient credits
```

**Root Cause:** Selected model (`meta-llama/llama-3.3-70b-instruct`) does not have a `:free` tag. OpenRouter charges credits for non-free model variants even if a free version exists.

**Resolution:**

Always append `:free` to OpenRouter model names when using the free tier:

```json
"primary": "openrouter/meta-llama/llama-3.3-70b-instruct:free"
```

Free models confirmed working:
- `openrouter/meta-llama/llama-3.3-70b-instruct:free`
- `openrouter/google/gemma-3-27b-it:free`
- `openrouter/mistralai/mistral-small-3.1-24b-instruct:free`

---

### ❌ Issue #7 — API Rate Limit on Free OpenRouter Models

**Context:** OpenClaw was running, WhatsApp was linked, but AI responses stopped after a few messages.

**Error (from dashboard):**
```
⚠️ API rate limit reached. Please try again later.
```

**Root Cause:** OpenRouter free tier models have strict rate limits (~20 requests/min, low daily caps). With an always-on agent, limits are hit quickly.

**Resolution Options:**

**Option A — Use Groq Free API (Recommended)**
Groq provides 14,400 free requests/day — far more generous than OpenRouter free tier.

1. Sign up at https://console.groq.com
2. Create API key (`gsk_...`)
3. Add to `openclaw.json`:

```json
"groq:default": {
  "provider": "groq",
  "mode": "api_key",
  "apiKey": "YOUR_GROQ_KEY"
}
```

4. Set primary model:
```json
"primary": "groq/llama-3.3-70b-versatile"
```

**Option B — Use OpenRouter Auto-Router**
```json
"primary": "openrouter/openrouter/free"
```
Acts as a free model load balancer — rotates between available free models automatically.

**Option C — Use Ollama Locally (Zero Rate Limits)**
```powershell
ollama serve
```
```json
"primary": "ollama/qwen3:4b"
```

---

### ❌ Issue #8 — Ollama Model Discovery Fails in Wizard

**Context:** Running `openclaw onboard` wizard on Windows, Ollama was not listed as a provider and model discovery failed.

**Error:**
```
Failed to discover Ollama models: TypeError: fetch failed
```

**Root Cause:** Ollama's local API server (`http://localhost:11434`) was not running when the wizard attempted to discover models. The wizard runs discovery at startup.

**Resolution:**
1. Start Ollama first in a separate PowerShell window:
```powershell
ollama serve
```
2. Keep that window open
3. Then run `openclaw onboard` in a second window

**Important:** Ollama must be running every time OpenClaw starts. It does not auto-start with the system.

---

## 🛠️ Key Commands Reference

```powershell
# Ollama
ollama serve                    # Start Ollama server (keep window open)
ollama run qwen3:4b             # Test model directly in terminal
ollama list                     # List downloaded models
ollama pull qwen3:4b            # Download a model

# OpenClaw
openclaw gateway start          # Start the OpenClaw gateway
openclaw stop                   # Stop the gateway
openclaw dashboard              # Open browser UI
openclaw doctor --fix           # Auto-fix config issues
openclaw onboard                # Re-run onboarding wizard
openclaw --help                 # Show all commands

# Config
notepad "$env:USERPROFILE\.openclaw\openclaw.json"   # Edit config
```

---

## 📊 Free Provider Comparison

| Provider | Daily Free Limit | Best Model | Rate Limits | OpenClaw Support |
|---|---|---|---|---|
| **Groq** | ~14,400 req/day | llama-3.3-70b-versatile | ✅ Very generous | ✅ Native |
| **Ollama (local)** | Unlimited | qwen3:4b (4GB VRAM) | ✅ None | ✅ Native |
| **OpenRouter :free** | ~few hundred | gemma-3-27b | ⚠️ Hits fast | ✅ Native |
| **Google Gemini** | Generous | gemini-2.5-flash | ✅ Good | ✅ Native |

---

## 💡 Lessons Learned

1. **Always use `--ignore-scripts`** when installing OpenClaw on Windows if you're using Ollama — native builds are not needed
2. **Start Ollama before OpenClaw** — it must be running for model discovery to work
3. **Ollama needs a placeholder API key** in auth-profiles.json — it won't auto-configure
4. **OpenRouter `:free` tag is mandatory** — without it you get billed
5. **Groq is the best free cloud option** for an always-on agent — 14,400 req/day is very practical
6. **`openclaw doctor --fix`** resolves most config schema issues automatically — run it after any manual config edit

---

## 🔗 Resources

- OpenClaw GitHub: https://github.com/openclaw/openclaw
- OpenClaw Docs: https://docs.openclaw.ai
- Ollama: https://ollama.com
- Groq Console: https://console.groq.com
- OpenRouter: https://openrouter.ai

---

*Tested on Windows with PowerShell — March 2026*
