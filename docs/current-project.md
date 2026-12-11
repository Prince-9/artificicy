# Current project and continuation recipe

## Latest state (11 December 2026)

See HANDOFF.md "Current state" for the layer stack, intro, chapter 2, chapter 3 and chapter 4 opening builds, and the scripting gotchas. The corner presenter is now Frame Size [220,348] at [1730,840]; split is [562,720] at [1520,540] (intro keeps [640,820]). These supersede the layout override below.

## Earlier layout override (superseded where it conflicts)

All eight chapters now use flat 2D elements. Source cameras are disabled and 3D layers flattened. Corner video is 264px square at [1708,540], with equal 80px outside margins and an 80px inter-column gap. Split video is 640×820 centered [1520,540]; graphic column spans x80–1120. Chapter instance expressions measure active scene visual bounds to fit the assigned column. The YouTube introduction window is disabled; 30.12–31.76s stays full-screen presenter. These rules supersede historical settings further below. Local implementation/check files are in work/layout-all; final.json has no expression errors, and native frame checks were reviewed. No movie was exported.

## Local assets (relative to the editing workspace)

- Canonical AEP: outputs/after-effects/Artificicy_AI_Hook_Editable.aep. Its filename is historical; it now contains the whole video. Do not rename or move it without relinking Premiere.
- Production scripts and check results: work/ae, work/presenter, work/section2 through work/section5, work/remaining, work/final-chapters and work/recovery. These are local session artifacts, not bundled tool implementations. Inspect before reuse; many early scripts reflect superseded styles.
- Supplied media directory: the user's Artificicy video folder, containing Script and voiceover, Screen recordings, Part 1 to 3 - HeyGen 6 Model.mp4, and Part 4 to End - HeyGen 3 Model.mp4. Obtain the local paths from the AEP rather than guessing another user's home directory.
- Logos and original hook assets: outputs/after-effects/assets. Preserve media links.

## Master timeline (60 fps)

| Chapter | Start frame | End frame, exclusive | Content |
|---|---:|---:|---|
| S01 - HOOK - MASTER | 0 | 2016 | Hook |
| S02 - WHAT IS AN AI AGENT - MASTER | 2016 | 2798 | Chat versus agent |
| S03 - AGENTS JOB - MASTER | 2798 | 4229 | Update overload and research brief |
| S04 - CONNECT YOUR APPS - MASTER | 4229 | 5914 | Gemini / Google Workspace setup |
| S05 - GIVE YOUR AGENT INSTRUCTIONS - MASTER | 5914 | 9758 | Readable native prompt walkthrough |
| S06 - RUN AND REVIEW - MASTER | 9758 | 12010 | Send, research, report, sources, revision |
| S07 - SCHEDULE YOUR AGENT - MASTER | 12010 | 14208 | Daily schedule and limits |
| S08 - YOUR NEXT AGENT - MASTER | 14208 | 16232 | Recap, safety, comments and end screen |

Master duration is 270.533333 seconds. Original voiceover ends at approximately 270.52 seconds. Frame rounding is intentional; do not insert chapter gaps or stretch narration.

## Presenter and layouts

Measured correlation against the original WAV found a consistent +0.80-second source offset in both HeyGen videos. First presenter layer startTime is -0.8. The second source begins at narration 70.48 seconds; its layer startTime is approximately 69.68. Both video audio streams are muted; the full original narration is a separate locked master layer.

PRESENTER - LAYOUT CONTROLS drives Frame Center, Frame Size, Corner Radius, Graphics Center and Graphics Scale. Edit those controls rather than hand-moving isolated presenter layers. A source-space rounded mask follows the frame size; transitions generally last 0.4–0.48 seconds. Standard square corner is 440×440; demonstration corner is 320×320. Standard split presenter center is [1550,540], size [640,820]. Channel introduction 30.12–31.76s reverses the split.

## Approved revisions to preserve

- Reset and closing-hook text are large, bold overlays above the presenter without boxes. Original covered reset, Deepesh and closing-hook scenes and their backing surface are disabled during those ranges. Deepesh's visible lower third remains above video.
- ChatGPT, Claude and Gemini tabs use original product logos instead of visible names.
- Completed document card becomes green; blue completion tick is disabled. “You just / check the result.” is larger kinetic type outside the white panel.
- Schedule text uses a Source Text TextStyle fill expression: selected white, unselected gray. Avoid reusing mutable TextDocument objects for different color keys. Heading/task icons stay blue.
- Approved channel panel is enlarged and tilted clockwise; inspect the existing scale/rotation rather than multiplying again.
- Latest recording revision removed all recording crop masks and fits the full 3360×2100 source at about 39.0476% in scene space. Presenter masks are intentional and must remain. Do not restore older cropped demonstration recipes.
- Native prompt editing includes personal fields, the follow-up revision (191.92–196.88s), and the schedule-plan paste. Schedule prompt is editable text in S07.C01 - EDITABLE SCHEDULE PROMPT.
- End screen contains two labeled slots. Actual video links must be assigned in YouTube Studio; these are not already clickable links.

## Reliability and verification

Save to the explicit canonical AEP, then make a file-copy checkpoint. Read back app.project.file.fsName. An old recovered project previously lacked newer edits; preserve it separately before opening the canonical file. If current canonical state contains intended unsaved edits, checkpoint disk and save them, rather than discarding them.

After a timeout inspect state and bridge log before retrying. A queued script may execute late. A successful process launch is not proof of script completion. Use a unique result file and verify its timestamp. If neither a read-only probe nor script runs, ask the user to dismiss AE dialogs and use Check for Commands Now; never claim the change was applied while waiting.

Check chapter continuity, full-frame recording bounds, text overflow, expression errors, audio source/start/end and presenter audio mute. Earlier checks found no chapter gaps and unchanged narration. Latest uncropped-context revision is saved; do not imply a full continuous movie review was performed. No final video export was requested.

Premiere's saved Dynamic Link uses AE comp ID 498 (hex 1f2), ARTIFICICY - MASTER. Keep the AEP path stable. Native BridgeTalk to premierepro worked for read/write scripting without Windows UI control. Premiere importAEComps imports the master by name. Overwrite may also overwrite existing audio: preserve a saved checkpoint, use an empty temporary audio track and remove newly inserted master audio, then compare the existing audio state before saving. Never overwrite A1 blindly.
