# Motion Design Studio — Agent Workflow Rules

## Production Pipeline
Follow this exact order on every motion graphics project:

1. **Script** — Capture or write the raw script / voice-over text, exact claims/numbers, target audience, platform, and deliverables (16:9, 9:16).
2. **VO & Script Style Direction** (`vo-style-director`) — Deeply analyze the voice-over/script cadence, emotional arc, hook, and language (including Devanagari). Kill the obvious cliché, pick the primary (+ optional accent) style with an anchor visual metaphor, run the initial Viewer-POV critic gate, and present the Style Verdict.
   - **STOP & ASK FOR APPROVAL** before advancing past `vo-style-director`.
3. **Creative Direction** (`brand-intake`, `motion-brief-writer`, `motion-art-direction`, `color-motion`, `shot-composition`) — Lock brand palette/typography, creative thesis, style frames (2–4 key visual looks with per-beat background shifts), shot-by-shot storyboard (timing, camera move, transition, sound cue), and asset list (`alpha-cutout`, `threejs-scene`, `blender-animation`).
   - **STOP & ASK FOR APPROVAL** before advancing past Creative Direction.
4. **Video Creation & Voiceover Creation** (`motion-design`, `kinetic-typography`, `threejs-postprocessing`, `remotion-best-practices`, `sound-design`) — Produce/sync the voiceover audio (plus SFX hits, risers, and music bed) and build the motion graphics with real depth, parallax, eased curves/springs, anticipation, and overlapping action. Render the draft master (`ffmpeg-skill`, H.264 MP4, `yuv420p`, target aspect ratios 16:9 / 9:16, normalized loudness).
5. **Harsh Checker** (`ffmpeg-skill` + ruthless Viewer-POV audit) — Extract still frames / contact sheet across every beat and critique brutally like an impatient viewer scrolling at 11 PM: check 2-second hook power, flat-slideshow risk, overlaps/collisions, safe areas, typography/Devanagari legibility, pacing, and audio-visual sync. Fix every weak scene and re-render before finalizing.
6. **Final MP4 Output in Chat** — Deliver the verified, final MP4 video directly in chat (with key specs, duration, and QA summary).

## Non-Negotiable Quality Bar
- **Clear concept & hook in the first 2 seconds** — no slow black fade-ins or generic title intros.
- **Constant purposeful camera & depth movement** — 3D perspective, parallax layers, dollies/orbits, or dynamic zoom.
- **No flat slideshow look** — avoid static CSS/DOM boxes fading in linearly; use layered foreground/midground/background, glow/atmosphere, and motion continuity across transitions.
- **Consistent art direction** — unified palette choreography, intentional background shifts per beat, crisp typography hierarchy.
- **Motion synced to sound & voiceover** — visual accents and cuts land on spoken pivots and audio beats/transients.
- **Devanagari / Indic typography guardrail** (capability gap noted in research): When rendering Devanagari (Hindi/Marathi/Sanskrit), always verify HarfBuzz-shaped rendering (via browser/Chromium or Pango), use a Devanagari-capable font (e.g., Noto Sans Devanagari), and animate whole syllables/words rather than splitting combining matras.
- **License & safety hygiene** — never install proprietary/all-rights-reserved skills for client work; audit any new script for network calls, `eval()`, credential access, or destructive commands before execution.
