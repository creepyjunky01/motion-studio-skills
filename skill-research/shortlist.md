# Motion Design Agent Skills — Research & Vetting Shortlist

> **Status:** FINAL SHORTLIST — **Ready for your approval before Phase 6 (installation & organization).**
> **Date checked:** 2026-12-23
> **Style Direction:** **Universal / All-Style Motion Graphics** (per your instruction: *"I like many style, I want the skills that are use to create any all type of motion graphics design video"*). Because no reference videos were provided, the 30-pt **Style Match** axis is scored as **Multi-Style Versatility (30 pts)** across kinetic type, 2D/2.5D explainers, brand films, 3D/WebGL, glow/VFX, cut-outs, and 9:16/16:9 social formats.

---

## 1. Capability Map (Agency Motion Team)

| Capability Area | Primary Needs | Mapped Candidate Skills |
|---|---|---|
| **Client brand intake** | Brand guidelines, palette, fonts, tone, assets | `charlie947/motion-graphics-skills` (`brand-intake`) |
| **Creative direction & concept** | Concept framing, art direction, reference breakdown | `iart-ai/motion-design-skills` (`motion-art-direction`), `charlie947/motion-graphics-skills` (`reference-to-motion`) |
| **Script, hook & storyboard** | First-2s hook, pacing beats, shot list | `charlie947/motion-graphics-skills` (`motion-brief-writer`) |
| **Art direction (color, layout, type)** | Color systems, shot composition, Devanagari typography | `iart-ai/motion-design-skills` (`color-motion`, `shot-composition`) — *Devanagari font/shaping rules are a **GAP*** |
| **Kinetic typography & animation principles** | Timing, easing, anticipation, springs, word-synced type | `LottieFiles/motion-design-skill` (`motion-design`), `iart-ai/motion-design-skills` (`animation-principles`), `iart-ai/kinetic-typography-skills` |
| **3D & depth (Blender, Three.js, camera, parallax)** | True 3D camera moves, depth, cut-out 2.5D objects, shaders | `CloudAI-X/threejs-skills` (`threejs-lighting`, `threejs-animation`, `threejs-postprocessing`), `Moh4696/open-3d-skills` (`threejs-scene`), `RobLe3/cc-blender-skill` |
| **Compositing, VFX, glow & transitions** | Post-processing, glow/bloom, motion effects, transitions | `charlie947/motion-graphics-skills` (`motion-effects`), `CloudAI-X/threejs-skills` (`threejs-postprocessing`), `heygen-com/hyperframes` (`seam-craft`, `cut-the-curve`) |
| **AI image/video assets & background removal** | Alpha cutouts, object separation, transparent export | `Moh4696/open-3d-skills` (`alpha-cutout`), `Barty-Bart/motion-graphics` (`object-separation`) |
| **Sound design, music sync & beat editing** | Beat-synced cuts, SFX cue sheets, audio mixing | `iart-ai/motion-design-skills` (`beat-sync-editing`), `whaleyxbt/claude-motion` (`sound-design`), `Barty-Bart/motion-graphics` (`sound-effects` — *safety flag noted*) |
| **Rendering, export (9:16, 16:9) & visual QA** | Frame inspection, contact sheets, FFmpeg export, loudness | `kajisho5/ffmpeg-skill`, `charlie947/motion-graphics-skills` (`reel-export`), `haidrrrry/claude-remotion-skill` (render→inspect→fix loop), `remotion-dev/skills` (`remotion-render`) |

---

## 2. Candidate Comparison Table (Live GitHub Data — 2026-12-23)

All stars, forks, open issues, pushed dates, and licenses were verified directly via the GitHub API (`gh`) on 2026-12-23.

| Repository | Publisher | Stars | Forks | Open Issues | Last Push | License | Commercial Client Use? | Objective Score (/70)* | Status |
|---|---|---|---|---|---|---|---|---|---|
| [`remotion-dev/skills`](https://github.com/remotion-dev/skills) | Official (Remotion) | 10,087 | 1,149 | 31 | 2026-12-21 | No repo `LICENSE` file; see `remotion-license` skill | Free for individuals & teams ≤3; paid Company License for 4+ | **UNVERIFIED / Conditional** (pending team size) | Candidate |
| [`greensock/gsap-skills`](https://github.com/greensock/gsap-skills) | Official (GreenSock) | 20,344 | 1,374 | 25 | 2026-07-29 | MIT | Yes (MIT for skills; verify GSAP library terms separately) | **56 / 70** (low flat-animation fit noted) | Candidate (supporting) |
| [`LottieFiles/motion-design-skill`](https://github.com/LottieFiles/motion-design-skill) | Official (LottieFiles) | 4,925 | 403 | 13 | 2026-11-23 | MIT | Yes | **59 / 70** | **Recommended** |
| [`heygen-com/hyperframes`](https://github.com/heygen-com/hyperframes) | Official (HeyGen) — *stars are whole product repo* | 112,523 | 10,586 | 321 | 2026-12-23 | Apache-2.0 | Yes | **55 / 70** (HTML/CSS core; use selectively) | Candidate (selective) |
| [`kajisho5/ffmpeg-skill`](https://github.com/kajisho5/ffmpeg-skill) | Community | 18,571 | 1,405 | 28 | 2026-12-23 | MIT | Yes (local FFmpeg, no paid APIs) | **60 / 70** | **Recommended** |
| [`CloudAI-X/threejs-skills`](https://github.com/CloudAI-X/threejs-skills) | Community | 5,575 | 659 | 2 | 2026-12-23 | MIT | Yes | **58 / 70** | **Recommended** |
| [`iart-ai/motion-skills`](https://github.com/iart-ai/motion-skills) (hub) / [`motion-design-skills`](https://github.com/iart-ai/motion-design-skills) | Community / Commercial studio (iArt) | 3,571 / 352 | 432 / 55 | 2 / 1 | 2026-12-09 / 2026-12-08 | MIT | Yes | **58 / 70** | **Recommended** |
| [`haidrrrry/claude-remotion-skill`](https://github.com/haidrrrry/claude-remotion-skill) | Community | 1,947 | 256 | 5 | 2026-12-08 | MIT | Yes (note Remotion runtime license if 4+ seats) | **55 / 70** | Candidate |
| [`Barty-Bart/motion-graphics`](https://github.com/Barty-Bart/motion-graphics) | Community | 1,916 | 246 | 3 | 2026-10-13 | MIT | Yes | **50 / 70** *(safety note on `sound_pass.py`)* | Conditional |
| [`whaleyxbt/claude-motion`](https://github.com/whaleyxbt/claude-motion) | Community | 1,170 | 152 | 0 | 2026-11-08 | MIT | Yes | **54 / 70** | **Recommended** (sound design) |
| [`charlie947/motion-graphics-skills`](https://github.com/charlie947/motion-graphics-skills) | Community | 1,107 | 147 | 2 | 2026-10-11 | MIT | Yes | **55 / 70** | **Recommended** |
| [`Moh4696/open-3d-skills`](https://github.com/Moh4696/open-3d-skills) | Community | 822 | 99 | 3 | 2026-11-30 | MIT | Yes | **54 / 70** | **Recommended** |
| [`RobLe3/cc-blender-skill`](https://github.com/RobLe3/cc-blender-skill) | Community | 268 | 31 | 0 | 2026-10-12 | MIT | Yes (requires local Blender 5.x) | **50 / 70** | Experimental / Optional |
| [`majidmanzarpour/blender-game-skills`](https://github.com/majidmanzarpour/blender-game-skills) | Community | 318 | 41 | 2 | 2026-12-03 | MIT | Yes (requires local Blender) | **46 / 70** | Secondary / Game-oriented |
| [`imMamdouhaboammar/motion-graphics-skills`](https://github.com/imMamdouhaboammar/motion-graphics-skills) | Community | 100 | 23 | 0 | 2026-12-18 | **Proprietary / All Rights Reserved** | **NO** | **0 (License Rejection)** | **REJECTED** |

*\*Objective Score (/70) covers User Trust (15) + Maintenance (10) + Safety (10) + License & Cost (10) + Preliminary Output Quality (25, UNVERIFIED vs your reference videos). **Style Match (30)** is withheld until `references/` videos are provided.*

Additional discovered repos (not fully audited yet, noted for context):
- [`nexu-io/openmotion`](https://github.com/nexu-io/openmotion) — 20,722 stars, 2,079 forks, Apache-2.0, pushed 2026-12-23 (*whole product repo*, "turn a reference video into editable motion graphics").
- [`lemomo-ai/lemo-opuscar`](https://github.com/lemomo-ai/lemo-opuscar) — 32,330 stars, 4,299 forks, `other` license (needs inspection), pushed 2026-11-26.
- [`zhuyansen/awesome-claude-video-skills`](https://github.com/zhuyansen/awesome-claude-video-skills) — 4,174 stars, 409 forks, pushed 2026-12-22 (curated directory).
- [`frankxai/awesome-motion-design-agent-skills`](https://github.com/frankxai/awesome-motion-design-agent-skills) — 368 stars, 80 forks, pushed 2026-12-22 (curated directory).
- [`iart-ai/kinetic-typography-skills`](https://github.com/iart-ai/kinetic-typography-skills) — 62 stars, 14 forks, MIT, pushed 2026-12-08.
- [`iart-ai/webgl-animation-skills`](https://github.com/iart-ai/webgl-animation-skills) — 93 stars, 12 forks, MIT, pushed 2026-12-08.
- [`iart-ai/generative-illustration-skills`](https://github.com/iart-ai/generative-illustration-skills) — 11 stars, 8 forks, MIT, pushed 2026-12-08.
- [`Mort1d/motion-graphics-skills`](https://github.com/Mort1d/motion-graphics-skills) — 105 stars, 6 forks, pushed 2026-09-30.

---

## 3. Safety Audit Summary

Inspected root contents and executable scripts of finalist skills (no code was run or installed):

| Skill / Script | Findings | Verdict |
|---|---|---|
| `iart-ai/motion-design-skills/scripts/{contact-sheet.sh, probe-mp4.sh, seek-shot.sh}` | No network calls, no credential access, no `rm -rf`, no `eval`/`exec`/`base64` | **PASS** |
| `Moh4696/open-3d-skills/skills/alpha-cutout/scripts/{key.py, plate.py}` | Uses `subprocess.Popen` only to pipe frames into local `ffmpeg`; no network calls, no secrets, no deletions | **PASS** |
| `Barty-Bart/motion-graphics/skills/sound-effects/scripts/sound_pass.py` | **FLAG:** Line 24 uses `eval()` on local `ffprobe` stdout (`r_frame_rate`); Line 62 runs `curl -fsSL -o <file> <url>` to download runtime sound assets from external URLs | **FLAGGED (needs manual review before use)** |
| `Barty-Bart/motion-graphics/skills/sound-effects/scripts/report.py` | No flagged patterns | **PASS** |
| `LottieFiles/motion-design-skill`, `greensock/gsap-skills`, `charlie947/motion-graphics-skills`, `whaleyxbt/claude-motion/sound-design` | Pure Markdown (`SKILL.md` + references), no executable scripts in audited folders | **PASS** |
| `kajisho5/ffmpeg-skill` | Local Python stdlib scripts wrapping FFmpeg; GitHub code search across `scripts/` found **zero** hits for `urllib`, `eval(`, `API_KEY`, or `rm -rf` (`requests` hits were prose/docs/benchmarks). | **PASS (`scripts/`)** |
| `heygen-com/hyperframes`, `remotion-dev/skills` | Official publisher repos; `remotion-license` mentions optional MCP checkout flow when user asks to buy a license | **PASS (markdown-level)** |

---

## 4. Provisional Recommended Set (Max 12 Skills — Pending Reference Video Match)

This 12-skill shortlist maximizes agency-level coverage while avoiding flat HTML/CSS-only output and respecting commercial licensing:

1. **`brand-intake`** from [`charlie947/motion-graphics-skills`](https://github.com/charlie947/motion-graphics-skills) — Client brand intake (MIT).
2. **`motion-brief-writer`** from [`charlie947/motion-graphics-skills`](https://github.com/charlie947/motion-graphics-skills) — Concept, hook, storyboard brief (MIT).
3. **`motion-art-direction`** from [`iart-ai/motion-design-skills`](https://github.com/iart-ai/motion-design-skills) — Art direction, look dev, visual consistency (MIT).
4. **`color-motion`** from [`iart-ai/motion-design-skills`](https://github.com/iart-ai/motion-design-skills) — Color choreography & palette transitions (MIT).
5. **`shot-composition`** from [`iart-ai/motion-design-skills`](https://github.com/iart-ai/motion-design-skills) — Framing, depth hierarchy, focal points (MIT).
6. **`motion-design`** from [`LottieFiles/motion-design-skill`](https://github.com/LottieFiles/motion-design-skill) — Universal timing, easing, anticipation & Disney principles (MIT, official).
7. **`kinetic-typography`** from [`iart-ai/kinetic-typography-skills`](https://github.com/iart-ai/kinetic-typography-skills) — Beat-synced kinetic type (MIT).
8. **`threejs-scene`** from [`Moh4696/open-3d-skills`](https://github.com/Moh4696/open-3d-skills) — 3D camera moves, depth & WebGL scenes (MIT).
9. **`threejs-postprocessing`** from [`CloudAI-X/threejs-skills`](https://github.com/CloudAI-X/threejs-skills) — Glow/bloom, VFX passes, shaders (MIT).
10. **`alpha-cutout`** from [`Moh4696/open-3d-skills`](https://github.com/Moh4696/open-3d-skills) — Background removal & 3D-looking cut-out layers (MIT).
11. **`sound-design`** from [`whaleyxbt/claude-motion`](https://github.com/whaleyxbt/claude-motion) — Cue sheets & SFX design (MIT; no `curl` downloads unlike `Barty-Bart/sound-effects`). *(Alternative: `beat-sync-editing` from `iart-ai/motion-design-skills`.)*
12. **`ffmpeg-skill`** from [`kajisho5/ffmpeg-skill`](https://github.com/kajisho5/ffmpeg-skill) — Local render, 9:16/16:9 reframe, loudness & QA (MIT; pending full script audit).

*Experimental / Swap-in candidates once references are analyzed:*
- `RobLe3/cc-blender-skill` (`blender-cameras`, `blender-lighting`, `blender-rendering`) — if references require true offline Blender 3D renders instead of Three.js (requires Blender 5.x hardware/install).
- `remotion-dev/skills` (`remotion-render` / `remotion-best-practices`) — if studio headcount ≤3 or paid license is acceptable.
- `heygen-com/hyperframes` (`seam-craft`, `cut-the-curve`, `reverse-any-video`) — selective transition/reverse-engineering craft.

---

## 5. Rejected Skills & Reasons

| Repository | Reason for Rejection |
|---|---|
| [`imMamdouhaboammar/motion-graphics-skills`](https://github.com/imMamdouhaboammar/motion-graphics-skills) | **License failure:** `LICENSE` is *Proprietary and Confidential (All Rights Reserved)*. Strictly prohibited for commercial/client work without prior written authorization. |
| [`Barty-Bart/motion-graphics`](https://github.com/Barty-Bart/motion-graphics) (`sound-effects`) | **Safety flag:** `sound_pass.py` calls `eval()` on `ffprobe` stdout and executes `curl -fsSL` to download external audio at runtime. Use `whaleyxbt/claude-motion` (`sound-design`) instead unless audited and stripped. |
| `greensock/gsap-skills` (as a *primary* motion skill) | Teaches flat DOM/CSS/JS GSAP timelines; prompt warns not to settle for flat HTML/CSS/GSAP. Keep only as optional reference if needed for specific web-rendered kinetic pieces. |
| [`whyashthakker/bgremover-video-skills`](https://github.com/whyashthakker/bgremover-video-skills) | 0 stars, 0 forks, no license, last pushed 2026-05-21. |

---

## 6. Overlaps & Potential Conflicts

- **Motion principles overlap:** `LottieFiles/motion-design-skill` vs `iart-ai/motion-design-skills/animation-principles` vs `whaleyxbt/claude-motion/motion-design`. Recommendation: keep **LottieFiles** as the canonical principles reference to avoid conflicting easing rules.
- **3D WebGL overlap:** `Moh4696/open-3d-skills` (`threejs-scene`) vs `CloudAI-X/threejs-skills` (18 granular skills). Recommendation: pair `threejs-scene` (holistic scene/camera workflow) with `threejs-postprocessing` (glow/VFX) rather than installing all 18.
- **Rendering stack overlap:** `remotion-dev/skills` (React) vs `heygen-com/hyperframes` (HTML/CSS/GSAP) vs `kajisho5/ffmpeg-skill` (post-production/export). Choose **one** primary renderer + `ffmpeg-skill` for QA/export.

---

## 7. Capability Gaps (No Strong Public Skill Verified)

1. **Devanagari kinetic typography & Indic shaping:** No vetted public agent skill specifically covers Devanagari conjunct shaping, HarfBuzz/font fallback, optical baseline alignment, or matra-safe reveal animations.
2. **Agency-grade AI image/video generation (asset pipeline):** Most code-first motion packs assume zero AI assets (`awesome-genmedia/skills` has only 63 stars, last pushed 2026-03-22).
3. **2.5D layered parallax "cut-out" lighting & rim-glow rigs:** `alpha-cutout` handles matting, but automated drop-shadow/rim-glow/depth-plane compositing tied to beats is only partially covered across Three.js/Blender skills.
4. **Local visual QA against reference frames:** Automated frame-by-frame aesthetic diffing against *your* `references/` folder needs a custom QA rubric once `style-analysis.md` exists (which can live in `.agents/AGENTS.md` in Phase 6).

---

## 8. Community Feedback & References

- **HyperFrames:** [r/LocalLLM review](https://www.reddit.com/r/LocalLLM/comments/1tq0fqc/hyperframes_review_heygens_htmltovideo/), [r/buildinpublic comparison vs Remotion](https://www.reddit.com/r/buildinpublic/comments/1so1vmm/anyone_tried_hyperframes_yet_been_using_remotion/), [HeyGen official beginner tutorial (YouTube)](https://www.youtube.com/watch?v=IDkycf5vfhI), [Claude Code + HyperFrames discussion](https://www.reddit.com/r/ClaudeCode/comments/1xqmvrt/claude_code_hyperframes_is_actually_insane_for/)
- **Remotion Agent Skills:** [Official docs](https://www.remotion.dev/docs/agents/skills), [r/MotionDesign setup guide](https://www.reddit.com/r/MotionDesign/comments/1qkqxwm/complete_guide_how_to_setup_remotion_agent_skills/), [r/ClaudeCode impressions](https://www.reddit.com/r/ClaudeCode/comments/1qkmh4z/remotionvideo_skill_very_interesting_skill_but/), [YouTube demo](https://www.youtube.com/watch?v=qOZLHzl415k)
- **GSAP Skills:** [r/LovingAIAgents thread](https://www.reddit.com/r/LovingAIAgents/comments/1tr2blj/official_ai_skills_for_gsap_greensock_animation/), [YouTube walkthrough](https://www.youtube.com/watch?v=Qfc1gGi2WmU)
- **iArt Motion Skills:** [r/BestGitHubRepos post](https://www.reddit.com/r/BestGitHubRepos/comments/1wuvmte/motionskills_50_skill_packs_that_teach_your_ai/)
- **FFmpeg Skill:** [YouTube 4-editor test](https://www.youtube.com/watch?v=LDBgV3meyOQ), [Git News AI review](https://www.youtube.com/watch?v=UwA-ssH0owg)
- **Community Pack Roundups:** [AutoAE blog roundup (Nov 2026)](https://autoae.online/blog/motion-graphics-prompts-on-github)
