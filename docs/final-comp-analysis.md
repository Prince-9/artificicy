# Final master comp analysis (11 December 2026)

Read from the live AEP through the bridge. Stills only: no playback, audio or export check. Paths are relative to the editing workspace.

## Master

ARTIFICICY - MASTER, 1920x1080, 60 fps, 270.53 s, 83 layers. Canonical project outputs/after-effects/Artificicy_AI_Hook_Editable.aep. Voiceover is the bottom layer and is unchanged.

## Layer stack, top to bottom (indexes at time of analysis)

| Idx | Layer | Time (s) | Note |
|---|---|---|---|
| 1 | INTRO V3 SCENES | 0-28.8 | new intro scenes 2, 4, 6, 7 |
| 2 | CH4 GEMINI INTRO | 70.48-73.68 | Gemini logo, full video |
| 3 | CH2 AGENT OVERLAYS | 33.6-46.63 | six scenes |
| 4 | CH3 JOB OVERLAYS | 46.63-70.48 | eight scenes |
| 5 | OUTRO OVERLAY - THINKING | 257.6-261.0 | thinking bubble |
| 6 | YT OUTRO PAGE - MATCH CUT | 261.0-263.6 | YouTube-style page, four thumbnails |
| 7 | CHANNEL NAMEPLATE - ON VIDEO | 30.2-33.4 | drop shadow missing |
| 8 | INTRO OVERLAY - EASY WAY | 8.4-13.03 | bin crumple (A layers on), old happy agent (B layers disabled) |
| 9 | CH4 OVERLAYS - ON VIDEO | 76.56-84.88 | |
| 10 | INTRO GRAPHICS - SPLIT LEFT | 0-28.8 | existing scenes 1, 3, 5, 8, 9; faded out while new scenes play |
| 11-12 | PRESENTER - INTRO LOWER THIRD text, card | 28.8-30.12 | |
| 13-14 | VIGNETTE MATTE, FRAME OUTLINE | whole | disabled |
| 15 | PRESENTER - PART 4 ONWARD - SYNCED | 70.48-270.53 | push-in expression block 70.48-73.68 |
| 16 | PRESENTER - SYNCED VIDEO | 0-70.48 | push-in 56.64-59.2 (chapter 3) |
| 17 | INTRO V3 BG | 0-28.8 | dark scene for intro frame 6, below presenter |
| 18 | PRESENTER - LAYOUT CONTROLS | whole | Frame Size, Frame Center, Corner Radius |
| 19-66 | chapters 4-8 edit-inside comps with highlights and screen recordings | 84.85-270.53 | S04 to S08 |
| 67-71 | CH3 GRAPHICS, 03 JOB, CH2 GRAPHICS, 02 WHAT IS, 01 HOOK | chapters 1-3 | all disabled, kept for reference |
| 72-81 | BG1 mesh, BG2 brand blue, BG3 deep navy, BG4 blueprint | chapter ranges | |
| 82 | Pearl background - full video | whole | |
| 83 | FULL ORIGINAL VOICEOVER - UNCHANGED | 0-270.52 | |

Also disabled: S04 INTRO - GEMINI LOGO ONLY and S04 INTRO - WHITE SPLIT BACKGROUND (70.48-73.68).

## Intro scene map (storyboard intro_storyboard_video3)

| Frame | Time (s) | Layout | Source |
|---|---|---|---|
| 1 | 0-3.1 | split [640,820] | INTRO GRAPHICS (existing) |
| 2 | 3.1-6.26 | corner | INTRO V3 SCENES (new) |
| 3 | 6.26-8.4 | corner, graphic enlarged to 132 percent at x 900 | INTRO GRAPHICS S3 (existing) |
| 3b | 8.4-9.5 | full video | INTRO OVERLAY A (bin) |
| 4 | 9.5-13.0 | full video, easy button overlay | INTRO V3 SCENES |
| 5 | 13.0-16.1 | split | INTRO GRAPHICS S5 |
| 6 | 16.1-18.4 | corner, spotlight + job card | INTRO V3 SCENES + INTRO V3 BG |
| 7 | 18.4-23.5 | corner, three cards with progress line, no ticks | INTRO V3 SCENES |
| 8 | 23.5-26.2 | split, clock | INTRO GRAPHICS S8 |
| 9 | 26.2-28.8 | split, schedule picker | INTRO GRAPHICS S9 |

Presenter layout keys (Frame Size / Center): split [640,820]@[1520,540] at 0, 3.07, 13.04, 16.05, 23.9, 26.24; corner [220,348]@[1730,840] at 3.55-7.9, 16.55-23.4; full [1920,1080]@[960,540] at 8.4-12.49 and from 29.28. INTRO GRAPHICS opacity keys hide it 3.07-6.26, 8.4-13.1, 16.05-23.5; its position is 620 (split) or 900 (enlarged corner); scale 112 split, 132 enlarged, 118 for frames 8.

## Other chapters

Chapter 2 (33.6-46.63): layout keys full 33.56, split [562,720] 33.92-41.2, corner [220,348]@[1730,840] 41.55-46.5. Chapter 3 (46.63-70.48): split/full/corner keys at 48.37-48.72, 56.30-56.64, 58.85-59.20, 60.70-61.04, 67.90-68.24, 69.33-69.68, full by 70.46. Chapter 4 first line (70.48-73.68): full video, 9 percent push-in, no layout change.

## Findings and known gaps

- Presenter mask renders about 1.14x the Frame Size values, so [562,720] gives about 640x820.
- A stray graphic position (790 instead of 620) pushed split-scene cards against the presenter; fixed.
- Text is regular weight because SpaceGrotesk-Bold did not resolve.
- Chapter 2 drawn logo marks are approximations; official files are needed.
- Nameplate shadow, background music, chapter 4 connect-dialog timing and word-level highlights not re-checked.
- No playback, audio or export verification.
