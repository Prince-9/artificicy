# Worked example: narrated AI-agent hook

This is a record of the production decisions and lessons. It is not a mandatory template for future videos.

## Inputs and fixed contract

The source project contained three screen recordings totaling roughly 7:47 and a final narration about 4:30. The voiceover was approved and not to be edited. A 33.6-second opening section became the motion-graphics hook. The original Premiere sequence was 3360x2100 at 25fps; the hook's final clean UI route used 1920x1080 at 60fps. Fit/fill must be handled deliberately when combining those aspect ratios.

## Routes used

1. Read and decompress the saved Premiere XML, resolve source media, probe metadata.
2. Build contact sheets, measure static ranges and locally transcribe the narration for anchors.
3. Assemble a first-cut XML around one continuous voiceover.
4. Prototype the hook in Remotion. An early Three.js version used glossy objects; the user rejected its AI-generated/jelly-like look.
5. Rebuild as flat UI with Geist and Lucide icons, one morphing surface, a cursor and restrained perspective moves. Render four temporal samples per 60fps output frame.
6. Rebuild natively in AE at the user's request: shape paths, editable text, master surface, 3D camera, source precomps and linked original audio. Segoe UI was used as an installed fallback.
7. Revise directly in AE with native JSX. No further Windows UI control after the user's instruction.

## Scene map for this example

| Range (s) | Purpose |
|---|---|
| 0-3.12 | Build-an-agent question; final minimal agent/input/Drive illustration |
| 3.12-4.35 | Coding question |
| 4.35-4.95 | Programmer question |
| 4.95-6.24 | Simple diagram, nodes then lines |
| 6.24-8.12 | Complex workflow, nodes then lines |
| 8.12-9.44 | Simplify/reset |
| 9.44-12.96 | Plain-English instruction |
| 12.96-16 | Pretyped prompt -> send -> AI reply |
| 16-18.4 | One job submitted |
| 18.4-19.85 | Research |
| 19.85-21.5 | Actual report illustration |
| 21.5-23.52 | Saved-to-Drive confirmation |
| 23.52-28.8 | Recurring schedule and toggle |
| 28.8-30.12 | Presenter |
| 30.12-31.76 | Brand, later replaced by user's channel recording/camera |
| 31.76-33.6 | First-agent handoff |

## Approved refinements

- Keep existing diagram icons; stagger their reveal, then draw lines with Trim Paths.
- Pretyped prompt, actual send action, then reply; no added scene length.
- Off toggle gray, on toggle blue, using the knob's timing.
- Keep user-created brand camera appearance in the master; correct collapsed transforms and local/global source-time mapping.
- Opening agent: round blue icon preferred over a processor-chip redesign.
- Document left and **original full-color** Google Drive icon right, both stationary.
- Only the agent gaze moves left-to-right; connections draw in the same direction. Remove progress/status clutter from the final minimal variant.

## Production bugs worth retaining as knowledge

Missing asynchronous report texture; malformed handmade checkmark; insufficient selected-label contrast; mismatched input/agent symbols; native child camera inheritance; wrong local/global media timing; shifted opacity keys after changing startTime; locked audio reordering; invalid indexed property handles; checkpoint saves defeating Dynamic Link updates.

## Evidence and limits

The session produced decoded, timestamp-checked browser MP4s; native AE saved/reopened projects; native frame reviews; media/voice sample checks; and verified AEP paths. Native revisions were not all rendered as a full movie, and human audio audition was not performed by the agent. The private source AEP/media and actual reference screenshots are not distributed here.
