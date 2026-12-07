# Screen recording first cuts and XML

## Inventory

Use ffprobe -v error -show_format -show_streams -of json input.mp4 to record durations, video dimensions, frame rates and audio streams. Inspect the source project for media links and existing timeline structure. A `.prproj` may be gzip-compressed XML; detect the header rather than assuming plain text. Prefer read-only analysis of the saved project, and remember it may lag unsaved editor state.

Premiere ticks commonly use 254016000000 ticks/second. Confirm frame-rate fields and their meaning before deriving timing; they may encode ticks per frame rather than frames per second.

## Analyze the right signal

- Make contact sheets or sample frames across the entire recording.
- Use low-resolution motion metrics to nominate static ranges; do not automatically discard every static screen.
- Identify long processing waits, setup hesitation, repeated scrolling and abandoned takes.
- Screen recordings often have no useful audio. Silence alone does not mean the picture is redundant.
- Prompt reading, document inspection and narrated explanations can need purposeful holds.
- Transcript timestamps guide topic alignment. Preserve the actual steps required to understand the task.

## Cut around approved narration

Keep the original voiceover as one continuous clip if the user says it is correct. Do not ripple-delete its time to shorten video footage. Assemble screen footage, justified holds and clearly planned cutaways around the fixed narration. Reusing a result as an opening preview can be editorially purposeful; distinguish that from accidental repeated capture.

Record each decision: sequence in/out, source file, source in/out and reason. Use seconds plus frame numbers, and state the sequence frame rate. A CSV edit list makes the cut reviewable.

## Interchange

FCP-style XML can describe a Premiere-importable first cut. Use absolute properly encoded file URLs for local media, unique clip IDs, consistent file references, explicit sequence dimensions/rate and correct source-rate in/out values. Include only the original voiceover audio when screen-recording audio is not requested. Do not accidentally duplicate it through linked source audio.

Check consecutive timeline ranges, media existence, source bounds, sequence duration and audio coverage. Parsing XML does not prove Premiere imported it correctly. If native import was not tested, say so. Do not modify the user's existing `.prproj` binary/XML in place just to force a reload.

## Useful FFmpeg patterns

```powershell
ffprobe -v error -show_format -show_streams -of json input.mp4
ffmpeg -i input.mp4 -vf "fps=1/5,scale=480:-2" work/frame-%04d.jpg
ffmpeg -i input.mp4 -vn -ac 1 -ar 16000 work/transcription.wav
ffmpeg -i narration.wav -t 33.6 -c:a pcm_s16le work/hook.wav
```

The last command is an example duration, not a channel-wide default. Trimming PCM to the approved section can preserve its sample content; compare samples to confirm. An AAC preview is compressed and should not be described as bit-identical to the WAV.
