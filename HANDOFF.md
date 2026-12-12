# Start here: current editing handoff

Since 13 December 2026 the main project is `f.aep` (kept outside this repository), replacing Artificicy_AI_Hook_Editable.aep wherever it is named below.

Updated 11 December 2026 (final analysis of the master comp: see "Current state" below). Read docs/user-preferences.md, this file, AGENTS.md, the brand guide and docs/current-project.md before editing. The user's latest request wins over historical recipes. The preference document supersedes conflicting rules below, particularly old layout transitions and native revision prompt instructions.

The active deliverable is a native After Effects project with eight chapters nested in ARTIFICICY - MASTER. Premiere links to that master, not the old hook. The local AEP, original recordings and voiceover are needed to continue the exact edit; they are not uploaded in this public repository.

Use the supplied bridge in integrations/after-effects only as documented there. Other tools remain upstream links, installed separately.

## Non-negotiable preferences

- Work directly in AE with scripting/MCP. No Windows UI control.
- Do not render/export a movie unless asked. Small internal frame checks are separate from a movie export; do not claim continuous playback was verified from stills.
- Original narration, speed and chapter timing stay unchanged.
- LAYOUTS (11 Dec, supersedes the 264px square corner): corner presenter is a portrait window, Frame Size [220,348] at Frame Center [1730,840] (bottom right), graphic fills nearly the whole screen. Split presenter: Frame Size [562,720] at [1520,540] renders about 640x820 for chapters 2-4 (the mask renders about 1.14x the Frame Size values); the intro keeps its approved [640,820] at [1520,540] (renders larger). Full-screen presenter passages stay full. The old 264 square at [1708,540] and the YouTube window are retired.
- All elements are now flat 2D. Cameras are disabled, perspective tilts removed. Do not restore older 3D treatments. Main chapter instances fit their active scene's actual visual bounds through expressions; do not size them from nominal card widths alone.
- Animate changes of layout continuously; no abrupt full-screen-to-corner cut.
- Screen recordings must show their complete frame, fitted inside the available area: no crop, zoom crop or hidden edges.
- Show native prompt motion graphics only while editing the prompt. Use real recordings for Send, research, results, source checking and other scheduling operations. The revision prompt and schedule-plan paste are native text, not recording excerpts.
- Keep designs minimal, balanced and readable. Use deliberate margins and hierarchy; golden-ratio and thirds placement are guides, not a reason to shrink text or obscure UI.
- Preserve user changes. Inspect the open project, canonical path, source IDs, expression errors and saved state first. Do not replay a build blindly after a timeout.

## Current state (11 December 2026)

Master ARTIFICICY - MASTER is 1920x1080, 60 fps, 270.53 s, 83 layers, canonical AEP outputs/after-effects/Artificicy_AI_Hook_Editable.aep. Narration (FULL ORIGINAL VOICEOVER - UNCHANGED, bottom layer) is untouched; presenter layers: PRESENTER - SYNCED VIDEO (0-70.48) and PRESENTER - PART 4 ONWARD - SYNCED (70.48+), both driven by PRESENTER - LAYOUT CONTROLS (Frame Size / Frame Center / Corner Radius effects). Corner Radius is expression driven; its keys are ignored.

Layer stack, top to bottom: native overlay comps (INTRO V3 SCENES 0-28.8, CH4 GEMINI INTRO 70.48-73.68, CH2 AGENT OVERLAYS 33.6-46.63, CH3 JOB OVERLAYS 46.63-70.48, OUTRO OVERLAY - THINKING 257.6-261, YT OUTRO PAGE - MATCH CUT 261-263.6, CHANNEL NAMEPLATE, INTRO OVERLAY - EASY WAY 8.4-13.03, CH4 OVERLAYS 76.56-84.88, INTRO GRAPHICS - SPLIT LEFT); intro lower third; presenter layers; INTRO V3 BG (dark frame-6 background, deliberately placed BELOW the presenter so the corner video stays visible); layout controls; chapter 4-8 edit-inside comps with screen recordings; background mesh layers; Pearl background; voiceover. Chapters 1-3 old graphics (01 HOOK, CH2/CH3 GRAPHICS - SPLIT LEFT, 02/03 edit-inside) are disabled, not deleted. Disabled: S04 INTRO - GEMINI LOGO ONLY, S04 INTRO - WHITE SPLIT BACKGROUND, vignette matte, frame outline.

Intro 0-28.8 s (storyboard intro_storyboard_video3, approved): 1 split (existing scene); 2 corner, three idea cards + worried bot (new, INTRO V3 SCENES); 3 corner, existing workflow scene enlarged by keys on INTRO GRAPHICS (scale 132, x 900); 4 full video + easy-button overlay, no stars; 5 split (existing chat); 6 corner, spotlight + job card (new; dark BG in INTRO V3 BG); 7 corner, search/document/Drive cards with progress line, no ticks; 8 split clock; 9 split schedule. INTRO GRAPHICS is hidden by opacity keys while the new scenes play (3.07-6.26, 16.05-23.5, 8.4-13.1); its position keys are 620 for split scenes and 900 for the enlarged corner scene. Do not change position back to 790: that made the chat and schedule cards touch the presenter.

Chapter 2 (33.6-46.63): CH2 AGENT OVERLAYS, six scenes, blue panel then white panel, ChatGPT/Claude/Gemini generic UI skeleton carousel (no logos), detailed chat window with text, manual steps, job-to-pipeline, report. Chapter 3 (46.63-70.48): CH3 JOB OVERLAYS, eight scenes (bubble, notification feed, schedule panel, ghost cards, case, pipeline, document, wave). Chapter 4 first line (70.48-73.68): full video, slow 9 percent push-in expression on the presenter, Gemini logo (official SVG rendered to 512 px PNG, after-effects/assets/logos/gemini_color_official_512.png) at the left. Outro: thinking bubble overlay then YouTube-style page with four user thumbnails (assets/yt_thumbs).

Verified only by still frames (saveFrameToPng at resolution factor 1). No playback review, no audio check and no export were done. Known gaps: bold Space Grotesk name did not apply (text is regular weight); older chapter-2 drawn logo marks are approximations and still need official files; channel nameplate drop shadow missing; background music not added; chapter 4 connect-dialog timing and word-level highlights not re-checked.

Full layer table, intro scene map, layout keys and gaps: docs/final-comp-analysis.md.

## Working method that the user expects

1. Write the storyboard first (HTML plus headless Chrome PNG, under outputs/after-effects/assets/storyboard), include the presenter position in every frame, send it, and wait for approval. Approved frames stay untouched; regenerate only the frames the user names.
2. Only after the user says "build it", build in AE through the bridge. Reuse existing scenes for approved frames, add new comps only for changed frames, disable (never delete) replaced layers.
3. Verify with still frames at representative times and show the user; save the canonical AEP; report what was not checked.

## AE scripting gotchas (bridge)

- Scripts must be pure ASCII (non-ASCII such as the ellipsis makes the bridge return success without running; use \u2026). Wrap in (function(){ try{app.endUndoGroup();}catch(e){} ... })(), poll ae_command.json until "completed", result in ae_mcp_result.json. Overwriting a queued command replaces it.
- Set layer.parent BEFORE setting position; the reverse makes AE rewrite the local position.
- setValue throws on a keyed property; use setValueAtTime. Reading some expression or ease-corrupted values throws "invalid numeric result": wrap in try/catch.
- Do not name a constant WH for both white and window height. Presenter Frame Size must be written explicitly with C.effect("Frame Size")(1).
- Blur effects on glow layers: turn Repeat Edge Pixels off, or a hard edge shows.

## First action for the next agent

Ask the host for the existing workspace only if it is not already attached. Locate outputs/after-effects/Artificicy_AI_Hook_Editable.aep and work/ under the editing workspace. Read the current AEP before assuming this document still describes its latest state. Confirm project path, ARTIFICICY - MASTER, eight chapter instances and the current Premiere link. Read docs/current-project.md for timing and recovery details.
