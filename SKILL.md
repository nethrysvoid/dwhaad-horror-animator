     ---
name: dwhaad-horror-animator
description: Zero-install 2D atmospheric horror animation studio skill modeled on @DWHAAD (Don't Walk Home Alone After Dark). Use whenever the user asks to create an animated horror story, folklore horror short, Indian or global horror                                                                                                                                                                                                                                                          animation, creepy vignette, or 2D animated film without installing external software or paid AI video tools. Works in any AI coding/chat model (Gemini, Antigravity, Claude Code, Codex, Qwen, DeepSeek, Z.AI) by outputting a self-contained single-file HTML5 Canvas + Web Audio + MediaRecorder animation that plays and exports to video directly in any browser.
---

# DWHAAD Horror Animator (Zero-Install 2D Animation Skill)

Create atmospheric, studio-styled 2D animated horror films and vertical horror shorts inspired by **Don't Walk Home Alone After Dark (@DWHAAD)** across any folklore (Indian, North American, Japanese, Slavic, Latin American, African, or original urban legends) — with **zero installed tools, zero Python/Node dependencies, and zero AI video generation APIs**.

Every animation is delivered as a **single self-contained `.html` file** powered by HTML5 Canvas, procedural cel-shaded vector art, multi-plane parallax cinematography, Web Audio API horror sound synthesis, and native browser `MediaRecorder` video export (`.webm`).

## When to Use

- The user wants a 2D animated horror story, short film, YouTube Short, or Instagram Reel in the style of `@DWHAAD`.
- The user wants Indian folklore horror (Chudail, Pichal Peri, Yakshi, Brahmarakshas, Nale Ba, haunted havelis, banyan crossroads) or global folklore horror animated automatically.
- The user wants an end-to-end horror story + visuals + sound design + downloadable video without installing Blender, After Effects, FFmpeg, or paid AI video generators.

## Core DWHAAD Aesthetic & Storytelling Rules

Read `references/dwhaad-a2z-analysis.md` for the complete A-to-Z breakdown and `references/folklore-presets.md` for culture-specific palettes and entities. Always enforce these 7 non-negotiable pillars:

1. **Format Selection**:
   - **Cinematic Short Film**: `2.35:1` anamorphic widescreen (`1280x544` canvas) — best for 1–5 minute narrative stories (*Kali*, *The Worm*, *The Devil's Rock*).
   - **Viral Short / Reel**: `9:16` vertical (`720x1280` canvas) — best for 15–60 second dread vignettes (*Dead End*, *Don't Look Up*).
2. **Warm-vs-Cold Twilight Palette**:
   - Deep indigo/slate shadows (`#0b0e17`, `#141926`), muted twilight sky (`#2b3447`), warm sodium-vapor streetlight or oil-lamp amber pools (`#e89448`, `#f5c16c`), cold phone-screen cyan (`#7ec8e3`), and crimson (`#9e1922`) reserved strictly for the climax.
3. **Cel-Shaded Ink Linework & Rim Lighting**:
   - Clean 2–3px dark charcoal/sepia ink outlines (`#141118`), flat muted fills, 1-step shadow overlays, and directional warm/cold rim highlights facing active light sources.
4. **Withholding & Silhouette Horror**:
   - Never show the monster clearly in early scenes. Escalate in order: (a) environmental omen, (b) audio/whisper lure, (c) two tiny glowing pinprick eyes in pitch darkness, (d) colossal or uncanny silhouette revealed only by a lightning flash, flickering streetlight, or phone flashlight.
5. **5-Beat Dread Narrative Arc**:
   - **Beat 1 (Mundane Twilight)**: Everyday isolation (walking home after work, waiting for a ride, quiet village road, phone texts).
   - **Beat 2 (The Omen)**: Missing posters, flickering lamp, radio static, stray dog barking then going silent, backwards footprints.
   - **Beat 3 (The Lure / Threshold)**: A familiar voice calling for help from a dark underpass, banyan grove, cornfield, or doorway.
   - **Beat 4 (The Reveal & Climax)**: Silence drop (1.0–1.5s) -> pinprick eyes -> flash reveal -> terror beat.
   - **Beat 5 (Title Card & Epilogue Stinger)**: Glowing burnt-orange tracked title card on pure black, followed by a 4-second chilling aftermath shot (e.g., a new Missing poster, an empty sandal, a handprint on glass).
6. **Smart Limited Animation**:
   - Prioritize multi-plane parallax camera pans/push-ins, foreground silhouetted depth-of-field wipes, atmospheric particle loops (rain, snow, mist, embers, moths), blinking/eye-darts, subtle breathing, and light flicker.
7. **Procedural Web Audio Soundscape**:
   - Synthesize sub-bass dread drones (`45–60 Hz`), band-pass filtered wind/rain, rhythmic footsteps, accelerating heartbeat, sudden silence drops right before scares, and dissonant horror stings using the browser's built-in Web Audio API (plus optional Web Speech API narration/whispers).

## Workflow

### Step 1: Lock the Story Brief
Extract or choose sensible defaults (never block on unnecessary questions):
- **Folklore / Setting**: e.g., Indian banyan crossroads (Chudail / Pichal Peri), small-town snowy underpass (Wendigo), rural cornfield, Japanese midnight station, etc.
- **Aspect Ratio**: `2.35:1` (default for narrative films) or `9:16` (for Shorts/Reels).
- **Duration**: `30s–45s` (vignette) or `60s–120s` (multi-scene story).
- **Language**: English, Hindi, Hinglish, or any requested language for on-screen phone texts, captions, and optional narration.

### Step 2: Write the Shot-by-Shot Storyboard JSON
Structure the story into 5–8 timed scenes with exact durations, camera motions (`push`, `pan-left`, `pan-right`, `crane-down`, `shake`, `static`), lighting moods (`twilight`, `sodium-lamp`, `phone-glow`, `pitch-black`, `lightning`, `daylight-epilogue`), dialogue/subtitles, and audio cues (`drone`, `rain`, `footsteps`, `heartbeat`, `whisper`, `silence-drop`, `sting`).

### Step 3: Generate the Self-Contained HTML5 Animation
Clone `engine/dwhaad-studio-template.html` and customize the `STORY_CONFIG` object and custom scene/character/entity draw hooks so the file runs standalone with **zero external URLs, zero CDN imports, and zero installs**.

Ensure the generated HTML includes:
- Full HTML5 `<canvas>` renderer running at 30fps (deterministic timeline `t` in seconds so playback and video recording stay 100% synced).
- Procedural Web Audio engine synced to timeline cues (auto-initialized on Play/Export click).
- Built-in studio player bar: **Play/Pause**, **Restart**, **Aspect Ratio (`2.35:1` / `9:16`)**, **Captions Toggle**, and **Export Video (`.webm`)** using native `canvas.captureStream(30)` + `MediaRecorder`.
- Clean dark cinema UI so the animation is the centerpiece.

### Step 4: Deliver & Instruct
Save the file as `<story-slug>.html` (or present it directly in Canvas/artifact view if the host AI supports HTML preview). Tell the user:
1. Double-click `<story-slug>.html` in any browser (Chrome, Edge, Safari, Firefox) — no installs needed.
2. Click **Play** to watch with synchronized procedural horror audio.
3. Click **Export Video** to render and download the `.webm` video file directly from the browser.

## Gotchas

- **No External Assets**: Never reference external image URLs, Google Fonts CDNs, or MP3 links that fail offline or trigger CORS errors during `canvas.captureStream()`. Use system serif/sans-serif stacks and pure Canvas/WebAudio synthesis.
- **AudioContext Autoplay Policy**: Always start or resume `AudioContext` inside the Play/Export button click handler.
- **Deterministic Timeline**: Drive all motion, camera pans, rain/snow, and cues from elapsed `currentTime` (seconds), never frame counts, so 30fps recording and 60fps preview stay identically timed.
- **Subtlety Over Gore**: DWHAAD horror succeeds through mood, framing, negative space, and dread — keep darkness velvety, silhouettes crisp, and scares earned.
       
