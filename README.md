# DWHAAD Horror Animator — Zero-Install 2D Animation Skill

> **Create atmospheric 2D animated horror films & vertical horror shorts in the style of [@DWHAAD (Don't Walk Home Alone After Dark)](https://www.youtube.com/@DWHAAD) — with ZERO installed tools, ZERO Blender/FFmpeg, and ZERO paid AI video generators.**

Works out-of-the-box with **Google Gemini**, **Antigravity**, **Claude Code**, **OpenAI Codex**, **Qwen**, **DeepSeek**, **Z.AI**, **Cursor**, **Windsurf**, and any AI assistant that can read Markdown and generate HTML/JavaScript.

---

## Why This Skill Exists

Most horror animation workflows require installing FFmpeg, Blender, After Effects, Python libraries, or paying for AI video APIs. **DWHAAD Horror Animator** replaces all of that with a **single-file, zero-dependency HTML5 Canvas + Procedural Web Audio + MediaRecorder engine**.

1. Give your AI model any horror prompt (Indian folklore, urban legend, cryptid, village ghost, original story).
2. The AI follows `SKILL.md` and outputs **one standalone `.html` file**.
3. Double-click the `.html` file in Chrome, Safari, Edge, or Firefox to watch the **30fps cel-shaded 2D animation with synchronized procedural horror audio**.
4. Click **Export Video (`.webm`)** right inside the browser to download the rendered video with audio — **no software installation required**.

---

## What Makes @DWHAAD's Style Iconic (Built Into This Skill)

Based on an A-to-Z forensic analysis of *Kali*, *The Devil's Rock*, *The Worm*, *The Pine Creepers*, *Dead End*, and *Don't Look Up* (see [`references/dwhaad-a2z-analysis.md`](references/dwhaad-a2z-analysis.md)):

- **Dual Native Formats**: `2.35:1` Cinematic Widescreen for narrative shorts & `9:16` Vertical for YouTube Shorts / Instagram Reels.
- **Warm-vs-Cold Twilight Palette**: Deep indigo/slate shadows (`#0b0e17`, `#161c2c`), warm sodium streetlight/lantern pools (`#e89448`), cold phone-screen cyan (`#7ec8e3`), and crimson (`#9e1922`) reserved strictly for the climax.
- **Withholding & Silhouette Horror**: Environmental omen -> audio lure -> twin glowing pinprick eyes in pitch darkness -> brief lightning/flashlight silhouette reveal.
- **Smart Limited Animation**: Multi-plane parallax camera moves, foreground depth-of-field silhouettes, continuous rain/snow/mist/flicker loops, breathing/blinking/eye-darts, and hard cuts on audio drops.
- **Procedural Horror Audio**: Synthesized Web Audio sub-bass drones (`42–60 Hz`), filtered rain/wind, footsteps, heartbeat, 1.2s silence drops, and dissonant stings.
- **Signature Ending**: Glowing burnt-orange `AFTER DARK` title card followed by a chilling daylight/epilogue stinger.

---

## Folklore Presets Included

See [`references/folklore-presets.md`](references/folklore-presets.md) for full entity, environment, palette, and audio blueprints:

- **Indian Folklore**: Banyan Crossroads (*Chudail / Pichal Peri*), *Nale Ba* (Bengaluru urban legend), Abandoned *Haveli* (*Brahmarakshas / Bhoot*), Kerala Backwater *Yakshi*.
- **Global Folklore**: Hamelin Snowy Underpass (*DWHAAD Classic / Wendigo*), Japanese Midnight Station (*Kisaragi Station*), Slavic Pine Forest (*Leshy*), Latin American Riverbank (*La Llorona / El Silbón*).

---

## Zero-Install Setup (Works in Any AI Model)

### Option 1: Claude Code / OpenAI Codex / Gemini CLI / Antigravity
Clone or copy this folder into your agent's skills directory:

```bash
# Claude Code
git clone https://github.com/adarshpate657260/dwhaad-horror-animator.git ~/.claude/skills/dwhaad-horror-animator

# OpenAI Codex / Universal Agent Skills
git clone https://github.com/adarshpate657260/dwhaad-horror-animator.git ~/.agents/skills/dwhaad-horror-animator

# Google Gemini / Antigravity
git clone https://github.com/adarshpate657260/dwhaad-horror-animator.git ~/.gemini/skills/dwhaad-horror-animator
```

### Option 2: Qwen, DeepSeek, Z.AI, Gemini Web, ChatGPT, or Any Chat UI (Zero CLI)
1. Click **Code -> Download ZIP** (or open `SKILL.md` and `engine/dwhaad-studio-template.html`).
2. Attach or paste `SKILL.md` into your chat with Gemini, Qwen, DeepSeek, Z.AI, or Claude.
3. Ask: *"Using this skill, create a 45-second 9:16 Indian folklore horror animation about a Chudail under a foggy banyan tree."*
4. Save the returned HTML file and double-click it in your browser!

---

## Try the Included Demo Right Now

Download [`engine/dwhaad-studio-template.html`](engine/dwhaad-studio-template.html) and open it in any browser to watch **"The Banyan Underpass"** — a complete, zero-dependency Indian folklore horror short in `@DWHAAD`'s style with `2.35:1` / `9:16` switching, procedural horror audio, and one-click `.webm` video export.

---

## Repository Structure

```text
dwhaad-horror-animator/
├── SKILL.md                           # Universal AI Agent Skill specification
├── AGENTS.md                          # Entry point for Codex / Antigravity / multi-agent tools
├── README.md                          # Documentation & setup for all AI models
├── LICENSE                            # MIT License
├── references/
│   ├── dwhaad-a2z-analysis.md         # Complete A-to-Z @DWHAAD visual & audio breakdown
│   └── folklore-presets.md            # Indian & global folklore entity/scene presets
└── engine/
    └── dwhaad-studio-template.html    # Zero-install HTML5 Canvas + WebAudio + MediaRecorder engine
```

## License

MIT License — free to download, remix, and share.
