# Current user preferences

Updated 11 December 2026. These supersede conflicting historical examples. Keep recording new reusable corrections here.

- Native editable After Effects, scripting/MCP only; no Windows UI control. No movie export unless requested. Still checks do not establish continuous playback validation.
- Preserve narration, lip sync, scene boundaries and master duration. Use the canonical project for Dynamic Link. Preserve user edits; inspect before replaying scripts.
- Flat 2D throughout. No perspective tilt, 3D camera work or glossy AI-generated icon treatment.
- Blue #002FDD and its tints/shades, white #FEFFFF. Original product logos retain original colors when requested. Green completion was explicitly approved for the completed document card.
- Only Space Grotesk, JetBrains Mono and Corsiva. Space Grotesk is the primary readable family, with regular/medium/bold hierarchy. JetBrains Mono is for small technical labels/code. Corsiva is a rare short accent, never routine status or prompt text.
- Minimal copy: remove repeated filenames, descriptive filler, decorative step counters and duplicate status labels. Keep the exact full prompt, essential narration-relevant messages and useful chapter titles.
- All chat graphics use a recognizable AI chat interface skeleton: minimal header, conversation area, bottom composer and consistent native icons. No headings such as One job, Give it one job, A normal chat or Refine it in plain English above the conversation. No decorative title icon left behind after removing a heading.
- Pre-typed prompt, clear cursor-driven Send click, subtle button press and smooth reply reveal. No fake typing when the prompt is pre-typed. Use meaningful UI state changes inside existing scene timing.
- Remove decorative ticks/checkmarks across native graphics. Communicate completion with restrained color or the actual resulting document/interface. Do not modify real screen-recording UI to hide its genuine checks.
- Saved-to-Drive hook scene: the left side shows only a Google Drive website skeleton, not a confirmation card, big logo tile, headline or check badge. Retain presenter placement.
- Never put headings above screen recordings. Show the complete recording frame with no zoom, crop or hidden edges.
- No redundant descriptive headings inside illustration windows either: remove Coding?, A programmer?, A confusing diagram?, A complicated workflow? and equivalent labels. Keep actual chapter titles and essential message/prompt content.
- Remove black descriptive headings throughout graphics, including Every day, another update. Keep chapter title cards, actual prompt instructions, chat messages and functional UI text. Avoid introducing replacement headings on later revisions.
- Every heading removal must include a spacing pass: close the vacated header area, recenter surviving content within its panel, retain equal outer margins and keep the presenter gap. Do not leave title-sized blank space.
- Remove empty decorative composer bars when requested (normal-chat comparison scene). Keep meaningful chat controls where they serve the send interaction. Add restrained functional detail, not arbitrary skeleton bars.
- Schedule selection, icon and label must share one aligned row; keep toggle knob inside its track in both off/on states. Move complete UI groups together when reflowing.
- Agent output document: one clean paper panel, no stacked backing sheet, tick, duplicate document caption or overlap with the workflow row.
- Use native prompt graphics only when specifically requested. The revision example now uses the actual recording, including prompt editing; this overrides the old native-revision recipe.
- Corner presenter (SUPERSEDED 11 Dec, replaces the 264 square): portrait window, Frame Size [220,348] at Frame Center [1730,840], bottom right. Use it when the graphic should be nearly full screen; keep graphics clear of x>=1620, y>=666. Split presenter: [562,720] at [1520,540] renders about 640x820 (mask renders about 1.14x); the intro keeps its approved [640,820]. Keep an 80px-style gap between graphic and presenter in split scenes.
- Keep chosen presenter/recording sizes stable within a passage. Do not add shrinking/zooming transitions where a fixed layout was requested. Preserve explicit full-screen presenter passages.
- Refine spacing through aligned text, consistent card insets, adequate type size and deliberate hierarchy. Do not shrink text to satisfy a mathematical ratio. Fit complete scene bounds, including buttons and delayed reveals, not just a paper/card or currently visible element.
- Smooth motion with Easy Ease or equivalent ease functions. Preserve HOLD switches, recording time remaps and narration-driven highlight timing. Highlights follow measured words; unspoken lines do not highlight.
- Always use the original, official logos and icons for real products (Google Drive, Docs, Gemini, ChatGPT, Claude, Gmail, Calendar, etc.): correct shapes and brand colours, never redrawn lookalikes or single-colour approximations. Use the official asset file when the user supplies one; if only an approximation is available, say so and ask for the file. Keep official logos unaltered (no recolouring or distortion). Drive icon file: `after-effects/assets/google-drive-icon.svg`.

## Added 11 December 2026 (storyboard-first workflow and overlay style)

- Storyboard first, always: show every frame with the presenter position, wait for approval, then build when told "build it". Frames the user calls good must not change; regenerate only named frames. When asked to improve, send the existing storyboard first if requested.
- Overlays are transparent, minimal and premium, with no unnecessary text. Text is allowed only when the user asks for it (for example chat text in chapter 2 frame 3, the job card text). No headings or captions on graphics.
- No sparkles/stars where the user removed them (intro frames 4 and 6); no tick badges on the intro cards (frame 7). Do not reintroduce decorative marks.
- Layout vocabulary: split (graphic left, presenter right), corner (nearly full-screen graphic, small portrait presenter bottom right), overlay (full-screen presenter with a light overlay), full. Pick per scene as approved in the storyboard; dense graphics use corner or full screen.
- Chat/product skeletons for ChatGPT, Claude and Gemini are generic UI skeletons in each product colours with no logos. Where the user supplies an official file (Gemini SVG gemini-color.svg), render it to a transparent PNG and use it unaltered; never upscale a tiny raster (a 28 px logo looked soft).
- Worried or sad bot expressions use eyebrow strokes (inner ends raised), not extra text. Bot comps: AGENT BOT and AGENT BOT HAPPY (240x280).
- Presenter push-in on emphasis lines is an expression block on the presenter scale (ease in, ease back before the next layout change); record the exact range in the scene notes, not here.
- When one scene changes layout scale or position, restore the layer keys for every neighbouring scene and re-check alignment against the presenter (a stray position left the chat and schedule cards touching the presenter).

## Recent implementation notes

The report preview is one title plus the real report image. Chat headings and screen-recording headings are disabled. Prompt eyebrows/counters were removed but the full instructions remain. Hook send/reply and Drive skeleton were rebuilt natively. Role highlights follow measured narration. User-selected full-screen passages and stable split layouts must remain intact.

For each correction: implement, inspect a representative native frame, verify saved canonical state, and record any new reusable rule here. Do not claim checks that were not performed.

## Added 12 December 2026 (text animations)

- Text animations: always apply the recipe in `AGENTS.md` (left column, black shade not blue, small type, pill on the key word, whip-out exit). The user does not want to repeat these details.
- After each approval, update `AGENTS.md` and push the docs repo.
- Bottom-middle placement was chosen for the bot, search and Drive row (bottom black shade rising, even spacing).

## Sound design (2026-12-12)
- Use mostly UI/UX sounds; whooshes must be soft. Avoid heavy hits, booms and risers.
- SFX must be clearly audible: set levels from measured file peaks (about -9 to -12 dB peak), never a blanket -20 dB cut.
- In After Effects, keep SFX in the dedicated `SFX - SOUND DESIGN` comp.
- Music: relaxed hip hop or electronic, instrumental only (no rap vocals over narration), about 115-120 BPM. The user asked for it louder than the first 25 dB-under mix: keep it clearly audible under the voice and ride the volume with the visuals. Keep it in the `BGM - MUSIC` comp.
- SFX should be soft, not harsh, and match the type of animation (pop, tap, text tick, swipe, chapter swoosh, result chime). Cover every visible animation, not only the big moments.
- Preferred style (from the user's reference videos, 2026-12-12): sparse SFX. Chapter changes get one signature transition (airy whoosh, two short beeps, bright swish). Do not put pops or ticks on every animation; this replaces the "cover every animation" note above.

## Skydive glass background scope
- Keep the reusable Sculta glass stage available. Apply it only to scenes explicitly requested by the user; do not enable it globally.

## Skydive storyboard review

- Only the navy Skydive reveal (frame 03) was liked in the first Sections 1–2 review. Preserve it exactly and use its restrained navy-and-blue treatment as the reference for revising those sections. Other frames remain unapproved.

- During split-to-corner presenter transitions, move directly toward the corner with a monotonic eased path. Keep glass borders attached to the moving frame and reveal adjacent recordings only once the presenter clears their area.

- When explicitly requested, place kinetic text in the right column and mirror the feathered black shade and exit direction. Keep the presenter full-screen and reserve space for any following right-side overlay.

- For the S06 question, the user requested condensed reference-style typography. Impact is approved for this stacked treatment, with a vertical blue lead-in and white uppercase lines. Keep the usual font rules for other scenes unless asked.

- For the Skydive stacked caption, match the preceding Space Grotesk Bold caption, with white text, a black shadow and a blue fill behind the emphasized word.

- When requesting a visible black shadow behind kinetic captions, use a feathered black shade behind the text as well as the letter shadow, and verify the master frame.

- Ease animation keyframes smoothly throughout, retaining intentional hold cuts and existing scene timing.

- Reveal screen recordings after the moving presenter clears their area to prevent overlap.

- For a continuing icon transition, keep the same icon layer visible above the destination panel throughout the handoff and its interaction.
- For screen recordings on the glass stage, retain the full source frame with rounded corners, a subtle translucent rim and soft shadow. Keep the presenter clear of the recording.

- Skydive transitions follow the supplied B0ORCHd6VBM reference. Carry presenter position, scale and rounded mask continuously between scene layouts with a quick start and gentle settle. Reveal adjacent content after the presenter clears it. Preserve the established theme and scene timing.

- Approved adapting reference title reveals, phrase-by-phrase builds, stronger metric hierarchy and connected window handoffs to the existing Skydive theme. Preserve narration timing and independent layer structure. No movie export for this revision.

- Approved connected window reveal: recording opens through a directional crop while travelling about 50 px at fixed scale; presenter and recording use smooth starts and stops. Keep subsequent shots inside the same window with shorter directional reveals rather than repeated fade-ins. Preserve rounded corners, glass and narration timing.
- Apply the approved smooth fixed-scale window reveal consistently to all actual screen recordings. Move attached glass/rim/shadow with the recording, preserve audio and clip timing, and keep clear of presenter. Preserve purpose-built icon/app animations.
- Presenter layout movement and incoming graphics should overlap in time like the reference. Avoid a move-then-reveal pause; coordinate crop growth with presenter clearance rather than delaying all graphics until the presenter settles. Current test scope is opening 15 seconds only.
- Simultaneous presenter and graphics movement is now approved through the first minute. Preserve the existing narration and scene timing; avoid detached glass outlines during layout changes.

- User approved using iart-ai animation-principles and motion-art-direction. Current first-minute motion language: Premium cubic-bezier(0.4,0,0.2,1), 0.6s layout moves, no added overshoot, coordinated presenter/window/mask motion, restrained supporting animation and readable holds. Preserve user-directed simultaneous action over generic sequential reveals.

- Three-point cards: presenter remains full screen in foreground with cards composited behind him. All three glass cards keep identical dimensions, including the highlighted card; emphasis comes from tint/contrast, not enlargement. Prefer translucent glass with subtle blue/purple edges, rather than opaque panels or heavy neon glow. The user approved and requested the AE build; implemented in S10.


- S10 three-card entrance uses soft black shadows arriving just ahead of the glass. Keep all three cards neutral and equal-sized throughout. No first-card blue highlight.

- Storyboard every requested passage in context. Inspect the immediately preceding animation and design an explicit visual handoff into the first shot, then connect each subsequent phrase through shared elements and simultaneous presenter/graphics motion. Show transition timing and preserve established theme. Three glass cards use soft black shadows before entrance and remain neutral without first-card highlighting.

## Video 2 scene-specific preferences

- Follow the latest scene reference and explicit corrections. Glass treatment was requested for the shared-usage logos. Standalone logos have no surrounding boxes or names. Keep this exception scoped to that scene.
- For full-screen B-roll, hide the presenter for the requested interval and match the supplied framing. For split scenes, keep the presenter small and the visual large.
- Creative workspace reference: sharp, undistorted dark editing UI with a coral SUMMIT mountain poster, visible layers and adjustment sliders. Animate the cursor to the slider and move the canvas result in sync.
