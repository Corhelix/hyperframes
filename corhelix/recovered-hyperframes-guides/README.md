# Recovered Hyperframes guides (reference only)

HeyGen retired its step-by-step video workflow skills and guide pages from Hyperframes during 2026. This folder recovers them from the project's own git history so the Corhelix video system can read and lift from them. Nothing here is current upstream, and nothing here is loaded or run by any agent automatically. Do not run scripts from this folder.

Licence: Apache-2.0, copyright HeyGen, as for the rest of this repository (see LICENSE at the root). Files are byte-identical to the upstream commits named below.

| Folder | What it is | Upstream source |
|---|---|---|
| `2026-06-22-skills/` | The whole skills folder in its phase era: faceless-explainer with its phases and agents, general-video, motion-graphics, website-to-video, product-launch-video, pr-to-video, embedded-captions, hyperframes-animation, hyperframes-creative, hyperframes-core, hyperframes-media and the skill entry points of that date | heygen-com/hyperframes `d0f0ec29e78d` (22 Jun 2026). The faceless-explainer phases and agents folders were replaced by a script-driven version the same day (`1967901b5`, #1635) |
| `2026-06-25-graphic-overlays/` | The graphic-overlays skill (cards on talking-head footage: pacing table, card count, the four-question confirm) | `1494f715fb85` (25 Jun 2026). Renamed talking-head-recut in the next commit (`56859b618`, #1720) |
| `2026-10-21-retired-skills/` | Every skill file removed when the workflow skills were retired: embedded-captions, faceless-explainer, general-video, hyperframes-animation, hyperframes-audio, hyperframes-core, hyperframes-creative, hyperframes-keyframes, hyperframes-studio, motion-graphics, music-to-video, pr-to-video, product-launch-video, talking-head-recut, and files removed from hyperframes and media-use | As at `207c8a4daf64`, removed by `688229314fb2` (#5651, 21 Oct 2026, "retire the workflow skills") |
| `2026-10-21-docs-guides-before-trim/` | The guide pages as they were before their workflow steps were dropped | As at `11023821c6e7`, trimmed by `c4edac30` (21 Oct 2026) |
| `2026-10-25-docs-prompting/` | Six prompting pages deleted when the guides were merged: explainers, captions and talking heads, product launch, code and PRs, motion graphics, music and slideshows | As at `b054bb98febe`, deleted by `53531711` (#6359, 25 Oct 2026) |

Why: the Corhelix graphics system and video brief (Corhelix/video-edit, PR 49) needs the phase-by-phase procedures, hand-offs and numbers these guides held, and its audit (16 Dec 2026) compares against them.
