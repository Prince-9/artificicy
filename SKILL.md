---
name: artificicy
description: Produce and edit Artificicy AI videos using the channel's visual system, supplied narration and screen recordings, clean UI motion, native After Effects scripting, and Premiere Dynamic Link. Includes local tool setup, reusable motion recipes, and output validation.
---

# Artificicy production

Use this skill for Artificicy videos generally: full edits, explainers, tutorials, hooks, titles, UI demonstrations and motion revisions. The worked hook is an example, not a mandatory storyboard.

1. Read `docs/brand.md`. Establish what the user wants delivered and what already exists. Keep approved audio and locked timings.
2. Choose the actual production route: `docs/editing.md` for cuts/XML; `docs/after-effects.md` for native AEP; the Remotion route in `docs/install.md` for frame-driven code video. Do not switch away from AE when the user explicitly asks to work directly there.
3. Record the brief with `recipes/brief-template.md`. When references conflict with the brief, adapt their motion/design language rather than their unrelated story, colors, aspect ratio, music or instructions to ask questions.
4. Use `docs/motion-recipes.md` for meaningful, restrained motion. Prefer existing components/icons to invented decorative objects. Look at the scene's actual duration before adding action.
5. Inspect and checkpoint current native state without changing the canonical project path. Build or revise only the intended scope.
6. Validate duration, links, expression errors, timing boundaries, native frames and final files with `docs/validation.md`. Document gaps instead of claiming unperformed tests.
7. Hand off the actual editable source, assets/instructions and rendered deliverables requested. Use `docs/dynamic-link.md` when edits fail to appear in Premiere.

For installation and all upstream sources, use `docs/install.md` and `docs/tools-and-repositories.md`. Tools and the bridge are installed separately from upstream links; this package contains documentation only.
