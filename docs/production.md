# General video production workflow

## 1. Inspect before proposing changes

Inventory source footage, audio, script, references and existing project files. Identify the canonical project and the deliverable: XML/EDL, MP4, editable code, native AEP, or an edit in an existing project. Read current state instead of reconstructing from an old screenshot.

Determine dimensions and frame rates from sources and delivery needs. Do not silently make a 16:9 hook fill a 16:10 sequence by cropping it. State fit/fill consequences.

## 2. Lock the narration and timeline contract

Record source audio, start time, speed, level and allowed changes. When narration is approved, preserve it. Derive visual anchors from actual speech rather than reading time estimates. A request to add motion inside a scene does not authorize extending the master.

Define exact start/end intervals before building. Prefer integer frame positions at the chosen frame rate. Keep source and sequence time bases distinct in interchange formats.

## 3. Plan a story that belongs to the video

Examples of useful arcs: confusion -> simple action -> visible outcome; problem -> demonstration -> result; question -> evidence -> explanation. Do not impose the hook case study on every video. Each shot should carry one clear visual idea.

Use real screen recordings as evidence and design references. A stylized UI illustration should be described as such, not presented as an authentic live application capture. Do not invent news, account actions, completed tasks or claims to make the sequence look impressive.

## 4. Select the production route

- **Editing footage:** cuts and ordering using the script, screen action and editorial decisions; export XML when requested.
- **Native AE:** editable shape paths/text, actual camera/precomp hierarchy, linked media, original audio; suitable for direct editor revisions.
- **Remotion/code:** deterministic frame-driven React/SVG/CSS, with 3D only when useful; suitable for reusable scripted video and data/UI motion.
- **Other frameworks:** use only when they fit the request; a design skill does not override an explicit request to work directly in AE.

## 5. Build and review incrementally

Checkpoint user edits. Build one meaningful section at a time. Review first frames, mid-action, state boundaries and the final handoff. Keep text stable and readable. Use normal icons and actual brand assets. Remove unnecessary movement when the brief becomes busy.

For a short revision, inspect and render the changed range rather than rerendering an entire film unnecessarily. A full export is appropriate when requested or when preparing the final movie.

## 6. Validate and deliver

Use `docs/validation.md`. Keep editable projects, renders and creative approval as distinct states. Provide the real output paths and instructions to open/edit. Include linked assets, licenses/credits as appropriate, and remaining limitations.

For native AE, verify that the file actually saved at the canonical path; reopening or inspecting the native file is stronger evidence than a successful script return. For Premiere, verify the linked source path before diagnosing a stale server.
