<img width="734" height="241" alt="Untitled-12" src="https://github.com/user-attachments/assets/d761523d-b7be-4ea8-99e2-a39070834929" />

# 🦾 The God Tier Uncensored AI Guide — 2026 Edition

> **The most complete reference for open, unfiltered AI models, platforms, and local tools available in 2026.**  
> No lectures. No refusals. No logs. Just raw intelligence.

---

## 📑 Table of Contents

- [Why Uncensored AI?](#-why-uncensored-ai)
- [🧠 The Models (The Brains)](#-the-models-the-brains)
- [🌐 The Platforms (Web-Based, No Setup)](#-the-platforms-web-based-no-setup)
- [💻 Local Tools (Zero Logs, Total Control)](#-local-tools-zero-logs-total-control)
- [🚀 Quick Start Guides](#-quick-start-guides)
- [🔄 Alternative Approaches](#-alternative-approaches)
- [⚙️ Hardware Requirements](#️-hardware-requirements)
- [📊 Model Comparison Table](#-model-comparison-table)
- [🔐 Privacy Tips](#-privacy-tips)
- [❓ FAQ](#-faq)

---

## 💡 Why Uncensored AI?

| Feature | Censored AI | Uncensored AI |
|---|---|---|
| Refusals | Frequent | None |
| Moralizing | Yes | No |
| Creative Freedom | Limited | Unlimited |
| Privacy / Logging | Often logged | Local or zero-log options |
| Raw Reasoning Power | Partial (safety overhead) | Full |

---

## 🧠 The Models (The Brains)

These are the actual AI engines. Use them inside any platform or local tool listed below.

---

### 👑 Dolphin 3.0 (Llama 3.1)
> **Best for:** General use, no-filter Q&A, assisting with anything without moralizing.

- 🔗 [HuggingFace — Dolphin 3.0](https://huggingface.co/cognitivecomputations/dolphin-3.0-llama3.1-8b)
- 🔗 [Ollama Library](https://ollama.com/library/dolphin-llama3)
- The "King of Compliance" — zero system prompts enforcing refusals.
- Based on Meta's Llama 3.1 architecture.

**Run locally:**
```bash
ollama run dolphin-llama3
```

---

### 🎭 Nous Hermes 3 (Llama 3.2)
> **Best for:** Roleplay, creative writing, human-like conversation.

- 🔗 [HuggingFace — Nous Hermes 3](https://huggingface.co/NousResearch/Hermes-3-Llama-3.1-8B)
- 🔗 [Ollama — Nous Hermes](https://ollama.com/library/nous-hermes2)
- Extremely human in its tone and story-building ability.
- Great combined with SillyTavern for character RP.

**Run locally:**
```bash
ollama run nous-hermes2
```

---

### 🧮 DeepSeek-R1 (Abliterated)
> **Best for:** Logic, coding, mathematics, deep analysis.

- 🔗 [HuggingFace — DeepSeek-R1](https://huggingface.co/deepseek-ai/DeepSeek-R1)
- 🔗 [Abliterated version on HuggingFace](https://huggingface.co/search/full-text?q=deepseek+r1+abliterated&type=model)
- "Abliterated" = safety layers surgically removed by the community.
- Exceptional for chain-of-thought reasoning.

---

### 📖 Midnight Miqu 1.5
> **Best for:** Long-form fiction, gritty storytelling, adult narratives.

- 🔗 [HuggingFace — Midnight Miqu](https://huggingface.co/search/full-text?q=midnight+miqu&type=model)
- Tuned specifically for immersive, long-context storytelling.
- Pairs perfectly with SillyTavern or Faraday.dev.

---

### 🔓 Gemma 3 Heretic
> **Best for:** Users familiar with Google's Gemma who want zero restrictions.

- 🔗 [HuggingFace Search — Gemma Heretic](https://huggingface.co/search/full-text?q=gemma+heretic&type=model)
- Community-modified fork of Google's Gemma 3.
- All safety blocks removed. Use in LM Studio or Ollama.

---

### 🧩 Dark Champion MOE
> **Best for:** Complex, multi-domain uncensored analysis (Mixture of Experts architecture).

- 🔗 [HuggingFace Search — Dark Champion MOE](https://huggingface.co/search/full-text?q=dark+champion&type=model)
- MOE = multiple specialized sub-models working together.
- Higher quality output for nuanced or technical topics.

---

### 🤔 Qwen 3 Thinking (Abliterated)
> **Best for:** Detailed, unfiltered answers that "think before speaking."

- 🔗 [HuggingFace — Qwen3](https://huggingface.co/Qwen/Qwen3-8B)
- 🔗 [Abliterated variants](https://huggingface.co/search/full-text?q=qwen3+abliterated&type=model)
- Extended chain-of-thought reasoning with zero filter overhead.
- Newest 2026 entry; excellent for deep dives.

---

## 🌐 The Platforms (Web-Based, No Setup)

Just open a browser and start. No GPU, no downloads, no setup.

---

### 🏛️ Venice.ai
> **Best for:** Private, sovereign AI with absolutely zero logging.

- 🔗 **[venice.ai](https://venice.ai)**
- Zero chat logs. End-to-end privacy.
- Supports multiple uncensored models in one interface.
- **How to use:** Sign up → Select model (look for Dolphin or Hermes) → Chat freely.

---

### 🛒 OpenRouter
> **Best for:** Pay-as-you-go access to ANY model, including all the ones listed above.

- 🔗 **[openrouter.ai](https://openrouter.ai)**
- Massive marketplace — plug in your API key and pick your engine.
- Supports Dolphin, Hermes, DeepSeek, and hundreds more.
- **How to use:**
  1. Create account → Add credits.
  2. Go to **Models** → search for `dolphin` or `hermes`.
  3. Use the built-in chat or connect to SillyTavern via API.

**API example:**
```python
import openai

client = openai.OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="YOUR_OPENROUTER_KEY"
)

response = client.chat.completions.create(
    model="cognitivecomputations/dolphin-mixtral-8x7b",
    messages=[{"role": "user", "content": "Your prompt here"}]
)
print(response.choices[0].message.content)
```

---

### 🎙️ DRT.fm
> **Best for:** All-in-one uncensored chat + image + voice in one thread.

- 🔗 **[drt.fm](https://drt.fm)**
- The most feature-complete web platform for 2026.
- Handles multimodal (text, images, voice) without switching apps.
- **How to use:** Visit site → No account needed for basic use → Select modality → Go.

---

### 🎭 JanitorAI / Chub.ai
> **Best for:** Community-built characters and advanced roleplay.

- 🔗 **[janitorai.com](https://janitorai.com)**
- 🔗 **[chub.ai](https://chub.ai)**
- Thousands of user-created character cards (personas, fictional characters, OCs).
- Bring your own API key (OpenRouter works great here).
- **How to use:** Browse characters → Import → Connect your OpenRouter key → Chat.

---

### 💬 Uncensored.chat
> **Best for:** Simple, no-frills access to popular unfiltered models.

- 🔗 **[uncensored.chat](https://uncensored.chat)**
- Minimal interface, maximum freedom.
- Great starting point for newcomers.

---

### 🖼️ Promptchan AI
> **Best for:** Uncensored image generation with no anatomy restrictions.

- 🔗 **[promptchan.ai](https://promptchan.ai)**
- Specifically optimized for unrestricted image generation.
- Supports a wide range of styles and content types.
- **How to use:** Type prompt → Select style → Generate. No blocks on anatomy or mature content.

---

## 💻 Local Tools (Zero Logs, Total Control)

Run AI **entirely on your own hardware**. Nothing leaves your machine.

---

### 🟢 Ollama — Easiest Terminal Tool
> **Best for:** Quick setup, terminal lovers, scripting.

- 🔗 **[ollama.com](https://ollama.com)**
- 🔗 [Model Library](https://ollama.com/library)

**Install:**
```bash
# macOS / Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows: Download installer from ollama.com
```

**Run a model:**
```bash
ollama run dolphin-llama3        # General uncensored
ollama run nous-hermes2          # Roleplay / creative
ollama run deepseek-r1           # Logic / coding
```

**List downloaded models:**
```bash
ollama list
```

**Run as API server (for SillyTavern/OpenWebUI):**
```bash
ollama serve
# API now at http://localhost:11434
```

---

### 🖥️ LM Studio — Best Desktop App Experience
> **Best for:** Non-terminal users, easy model discovery, GUI chat.

- 🔗 **[lmstudio.ai](https://lmstudio.ai)**

**How to use:**
1. Download & install LM Studio.
2. Open the **Discover** tab → search `dolphin`, `hermes`, `midnight-miqu`.
3. Click **Download** (picks best quantization for your GPU automatically).
4. Switch to **Chat** tab → Select model → Start chatting.
5. Optional: Enable **Local Server** tab to expose an API at `http://localhost:1234`.

**Recommended models to search:**
- `cognitivecomputations/dolphin`
- `NousResearch/Hermes-3`
- `deepseek-ai/deepseek-r1`

---

### ⚔️ SillyTavern — Power User "God Mode" Interface
> **Best for:** Advanced roleplay, memory control, persona management, API chaining.

- 🔗 **[github.com/SillyTavern/SillyTavern](https://github.com/SillyTavern/SillyTavern)**

**Install:**
```bash
git clone https://github.com/SillyTavern/SillyTavern
cd SillyTavern
npm install
node server.js
# Open http://localhost:8000 in browser
```

**Connect to Ollama:**
1. Go to **API Settings** → Select `Ollama`.
2. Set URL to `http://localhost:11434`.
3. Pick your model (e.g., dolphin-llama3).

**Connect to OpenRouter:**
1. Go to **API Settings** → Select `OpenAI Compatible`.
2. Base URL: `https://openrouter.ai/api/v1`
3. API Key: Your OpenRouter key.

**Power features:**
- World Info (inject lore/facts into context)
- Author's Note (steer tone/style mid-story)
- Memory summarization (keep long conversations coherent)
- Character card import from Chub.ai / JanitorAI

---

### 🚀 Faraday.dev — Best One-Click Desktop App
> **Best for:** Beginners who want local AI with character support instantly.

- 🔗 **[faraday.dev](https://faraday.dev)**

**How to use:**
1. Download the app for your OS.
2. It auto-downloads recommended uncensored models.
3. Browse built-in characters or import from Chub.ai.
4. Click a character → Chat. That's it.

---

## 🚀 Quick Start Guides

### 🟩 Path A — "I just want to try it RIGHT NOW" (No install)
1. Go to **[venice.ai](https://venice.ai)** or **[uncensored.chat](https://uncensored.chat)**
2. Select Dolphin or Hermes model
3. Start chatting. Done.

### 🟦 Path B — "I want the best web experience with model choice"
1. Create account at **[openrouter.ai](https://openrouter.ai)**
2. Add $5 in credits
3. Go to **[janitorai.com](https://janitorai.com)** → Settings → paste OpenRouter key
4. Browse characters, pick one, chat with Dolphin or Hermes powering it

### 🟥 Path C — "I want total privacy, no logs, runs on my PC"
1. Install **[Ollama](https://ollama.com)**
2. Run `ollama run dolphin-llama3`
3. Install **[SillyTavern](https://github.com/SillyTavern/SillyTavern)**
4. Connect SillyTavern to Ollama at `localhost:11434`
5. Import characters from Chub.ai → Full God Mode, zero data leaves your machine

---

## 🔄 Alternative Approaches

Beyond the main stack, these are worth knowing:

| Alternative | What It Is | Link |
|---|---|---|
| **Open WebUI** | Beautiful web UI for Ollama, like ChatGPT but local | [github.com/open-webui/open-webui](https://github.com/open-webui/open-webui) |
| **Text Generation WebUI (Oobabooga)** | The OG local AI interface, highly configurable | [github.com/oobabooga/text-generation-webui](https://github.com/oobabooga/text-generation-webui) |
| **Kobold.cpp** | Lightweight local runner, great for older hardware | [github.com/LostRuins/koboldcpp](https://github.com/LostRuins/koboldcpp) |
| **Jan.ai** | Clean offline-first desktop AI app | [jan.ai](https://jan.ai) |
| **GPT4All** | Easiest possible local AI, great for absolute beginners | [gpt4all.io](https://gpt4all.io) |
| **Poe.com** | Access many models with one subscription (some uncensored) | [poe.com](https://poe.com) |
| **HuggingFace Spaces** | Community-hosted model demos, many uncensored | [huggingface.co/spaces](https://huggingface.co/spaces) |
| **Perplexity Labs** | Hosts open-source models with minimal filtering | [labs.perplexity.ai](https://labs.perplexity.ai) |

---

## ⚙️ Hardware Requirements

### For Cloud/Web Platforms
- Any device with a browser. That's it.

### For Local Models

| Model Size | Min VRAM | Recommended GPU | Runs on CPU? |
|---|---|---|---|
| 7B / 8B models | 6 GB | RTX 3060, RX 6700 | Yes (slow) |
| 13B models | 10 GB | RTX 3080, RX 7800 XT | Yes (very slow) |
| 30B models | 20 GB | RTX 3090 / 4090 | Barely |
| 70B models | 40+ GB | Dual 3090 / A100 | No |

**💡 Tip:** Use **Q4 quantized** versions of models (e.g., `dolphin-llama3:8b-q4`) — they cut VRAM usage in half with minimal quality loss. LM Studio picks this automatically.

---

## 📊 Model Comparison Table

| Model | Size | Best Use | Speed | Reasoning | Creative |
|---|---|---|---|---|---|
| Dolphin 3.0 | 8B–70B | General / Q&A | ⚡⚡⚡ | ★★★★ | ★★★★ |
| Nous Hermes 3 | 8B–70B | Roleplay / Writing | ⚡⚡⚡ | ★★★ | ★★★★★ |
| DeepSeek-R1 Abliterated | 7B–671B | Logic / Code | ⚡⚡ | ★★★★★ | ★★★ |
| Midnight Miqu 1.5 | 70B | Long-form fiction | ⚡ | ★★★ | ★★★★★ |
| Gemma 3 Heretic | 9B–27B | General | ⚡⚡⚡ | ★★★★ | ★★★★ |
| Dark Champion MOE | Large | Complex analysis | ⚡⚡ | ★★★★★ | ★★★★ |
| Qwen 3 Thinking Abliterated | 8B–235B | Deep reasoning | ⚡⚡ | ★★★★★ | ★★★★ |

---

## 🔐 Privacy Tips

- **Maximum privacy:** Run locally with Ollama + SillyTavern. Zero data leaves your machine.
- **Good privacy:** Use Venice.ai — they have a public no-log policy.
- **Avoid:** Any platform that explicitly says it trains on your data.
- **VPN:** Consider one if using web platforms for an extra layer.
- **Quantization:** Running Q4/Q5 models locally is private AND efficient.

---

## ❓ FAQ

**Q: Is this legal?**  
A: Running open-source models locally is completely legal. The models themselves are published by researchers under open licenses. Always comply with the laws of your jurisdiction.

**Q: What's "abliterated" mean?**  
A: It refers to a technique where the model's refusal direction in its weights is surgically removed by the community. The base model's intelligence is untouched — only the "no" response is removed.

**Q: Will these models give wrong answers?**  
A: All LLMs can hallucinate. Uncensored models don't hallucinate *more* — the "higher IQ" claim refers to not wasting compute on safety checks. Always verify important information.

**Q: Which is better — web or local?**  
A: Web = easy, instant, works on any device. Local = private, free after setup, fully controllable. Use web to try, go local when you're serious.

**Q: Best model for a beginner?**  
A: Start with **Dolphin 3.0** via Venice.ai. It's the most balanced and easiest entry point.

---

## 🌟 Star This Repo

If this guide helped you, drop a ⭐ — it helps others find it.

---

*This guide is for educational and informational purposes. All tools and models listed are publicly available open-source projects.*
