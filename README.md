<div align="center">

# 🧮 AI Production Cost & Reverse-Budget Calculator

**Estimate real-world 4K AI video, 4K photo, dubbing, and coding API costs — or enter any dollar cap to see what you can actually build.**

Zero login · Zero backend · Single-file offline HTML (`~140 KB`) · Live OpenRouter API sync · MIT License

[![Live Web App](https://img.shields.io/badge/Live_Web_App-navidixstudio.com-E5202A?style=for-the-badge)](https://navidixstudio.com/en/ai-cost-calculator.html)
[![GitHub Pages Demo](https://img.shields.io/badge/GitHub_Pages-Instant_Demo-2B6CFF?style=for-the-badge)](https://navidixstudio.github.io/ai-production-budget-calculator/)
[![Hugging Face Space](https://img.shields.io/badge/Try_on-Hugging_Face_Spaces-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/spaces/NavidixStudio/ai-production-budget-calculator)
[![Live OpenRouter Pricing](https://img.shields.io/badge/Pricing-Live_OpenRouter_API-63E2B7?style=for-the-badge)](https://openrouter.ai/api/v1/models)
[![License: MIT](https://img.shields.io/badge/License-MIT-7DD3FC?style=for-the-badge)](./LICENSE)

<br />

<img src="./demo.gif" alt="AI Production Cost & Reverse-Budget Calculator Live Demo (4K Upscale Hack + Reverse Budget)" width="900" />

</div>

---

## Why This Exists (Why Normal AI Calculators Lie)

Almost every AI cost calculator asks *"how many millions of input/output tokens do you want?"* — and completely ignores **video resolutions (`480p` → `4K`), filmmaker retry takes, 4K upscaling workflows, and reverse budgeting**.

Real directors, indie studios, YouTubers, and developers ask two much simpler questions:
1. **"I want to produce a 15-minute 4K video (`Seedance 2.5` / `Seedance 2.0 4K` / `Wan 3.0 Prime` / `Flux 3 Video`), 100 4K product photos, or 1 month of Cursor/Claude Code — what will it *actually* cost after retakes?"**
2. **"I have a hard cap of `$25` (or `$100` / `$500`) — what concrete deliverables and model stack give me the highest ROI?"**

### Example: The 720p → 4K Filmmaker Upscale Hack (Built In)

Nobody lands a final AI video shot on Take 1. With a realistic **2.5× director retake factor** on a 15-minute 4K project:

| Workflow | Raw Generation | Upscale Pass | Estimated Total | Savings |
| :--- | :--- | :--- | :---: | :---: |
| **Native 4K on every take** (`Seedance 2.5`) | 37.5 min @ 4K | — | **`$2,250`** | Baseline |
| **Native 4K on every take** (`Seedance 2.0 4K`) | 37.5 min @ 4K | — | **`$1,530`** | `32%` |
| **🔥 720p drafts + 4K Upscale ONLY on final 15m** | 37.5 min @ 720p | 15 min @ `FLUX Video Upscale 4K` | **`~$815`** | **`~64% saved`** |

---

## 67+ Late-2026 Models + 300+ Live OpenRouter LLMs

| Modality | Covered Engines (Verified Dec 2026) |
| :--- | :--- |
| **🎬 4K Video (16+ engines)** | `FLUX 3.1 Video`, `Seedance 2.5`, `Seedance 2.0 (4K)`, `HappyWan Prime`, `Wan 3.0 Prime`, `Flux 3 Video`, `Runway Aleph 2`, `Runway Gen-4.5`, `Grok Imagine Video 1.5`, `MiniMax Hailuo 3`, `Gemini Omni 1.2 Flash`, `Kling v3.0 Pro` & more |
| **📸 4K Photo & Vector (16+ engines)** | `Flux 3.1 Image`, `Gemini Nano Banana 3`, `Flux 3 Klein`, `Seedream 5.5`, `GPT Image 2.6 Sunburst & Flare`, `Riverflow v2.6 Pro`, `Qwen Image 2.1 Pro`, `Recraft V2 & V4.1 Pro Vector`, `Midjourney v7` & more |
| **🎙️ Voice, Dubbing & Avatars (11 engines)** | `ElevenLabs v4`, `HeyGen Avatar 6`, `Fish Audio S2.1`, `Lyria 3 Pro`, lip-sync dubbing & studio TTS |
| **💻 Live Coding & LLMs (300+ via OpenRouter)** | Live browser sync from `openrouter.ai/api/v1/models` covering `Claude Fable 5.2`, `GPT-6.3 Astra`, `Gemini 4 Neon`, `Grok 4.7`, `DeepSeek V4.1 Flash`, `GLM 5.4`, `MiniMax M4`, `Kimi K3.1` (with offline snapshot fallback) |

---

## Key Features Inside One Zero-Dependency File (`index.html`)

- **0ms Natural-Language Project Parser:** Type `"15 min 4K Seedance 2.0 video"`, `"100 4K Seedream 5.5 photos"`, or `"4h/day coding with Claude Fable 5.2"` — parses locally with zero API calls.
- **4-Resolution Video Ladder (`480p` · `720p` · `1080p` · `4K`):** Side-by-side comparison with native audio toggle and instant **720p → 4K Upscale Hack** switch.
- **Honest Retake Multiplier (`1×` / `2.5×` / `4×`):** Prevents mid-project budget shock.
- **Reverse-Budget Planner (`$5` → `$10,000+`):** Enter any budget cap + creative goal → generates **3 concrete stacks** (*Economy*, *Director Sweet Spot*, *Flagship Cinema*).
- **Live OpenRouter Public API Sync:** Direct client-side `fetch('https://openrouter.ai/api/v1/models')` — open CORS, zero API keys, instant live search across 300+ models.
- **📸 One-Click PNG Budget Receipt Export:** Generates a clean `1200×760` Obsidian quote receipt via HTML5 `<canvas>` ready for clients, producers, or Slack.

---

## Run Offline in 3 Seconds

```bash
git clone https://github.com/NavidixStudio/ai-production-budget-calculator.git
cd ai-production-budget-calculator
# Double-click index.html — runs locally in any browser, even completely offline!
```

Or try it live right now (no signup):
- **Canonical Bilingual Web App (EN / FA) + Direct Offline Download:** [navidixstudio.com/en/ai-cost-calculator.html](https://navidixstudio.com/en/ai-cost-calculator.html)
- **Live GitHub Pages Mirror:** [navidixstudio.github.io/ai-production-budget-calculator](https://navidixstudio.github.io/ai-production-budget-calculator/)
- **Live Interactive Hugging Face Space:** [huggingface.co/spaces/NavidixStudio/ai-production-budget-calculator](https://huggingface.co/spaces/NavidixStudio/ai-production-budget-calculator)
- **Run 470+ Models in One Workspace (Web + Remote MCP):** [navidixstudio.com/studio.html](https://navidixstudio.com/studio.html)

---

## More Open-Source Projects by Navidix Studio

- **[`ai-prompt-model-workbench`](https://github.com/NavidixStudio/ai-prompt-model-workbench)** — Offline AI Prompt Builder, 337+ Model Finder & multilingual BPE token estimator
- **[`navidix-studio`](https://github.com/NavidixStudio/navidix-studio)** — Full 470+ model Navidix Studio OS showcase & verified OAuth 2.1 Remote MCP Server (`com.navidixstudio/navidix-studio`)
- **[`inside-a-3nm-cpu`](https://github.com/NavidixStudio/inside-a-3nm-cpu)** & **[`geometry-of-meaning`](https://github.com/NavidixStudio/geometry-of-meaning)** — Zero-build 3D WebGL silicon & LLM transformer labs
- **[`awesome-ai-cinema-prompts-2026`](https://github.com/NavidixStudio/awesome-ai-cinema-prompts-2026)** — Dec 2026 cinema, 4K photo & coding prompt blueprints + 578 visual styles

---

## Contributing & License

Spotted a price drop or a new 2026 video/image/audio model? PRs updating `pricing-2026.json` are super welcome!

MIT License — **Built & Open-Sourced by [Mohammad Navidi](https://github.com/NavidixStudio)** (Founder & Solo Architect of [Navidix Studio](https://navidixstudio.com)). If this saved your production budget, a ⭐ on GitHub helps other creators and engineers discover it!
