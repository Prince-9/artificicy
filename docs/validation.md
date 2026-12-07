# Validation and delivery

## Native AE

- Confirm canonical save path, comp ID/name, duration, dimensions and fps.
- Check missing footage, enabled/solo states, parent links, source times and expression errors.
- Reopen the saved file when safe; verify the project actually exists on disk.
- Render first/mid/last frames and frames around changed transitions. Inspect text, icons, gaze, line direction, camera framing and click targets.
- If a full movie was not rendered, say so. Native stills do not prove continuous playback quality.
- Keep original narration source, audio levels, speed, start and effects unchanged when required.

## Code video

Drive all animation from frame/time. No live timers, unseeded random motion or carried physics state. Wait for local fonts/textures before capture. Do not use CSS transitions for export. The actual report rendered blank in an early pass because image loading was not awaited.

For restrained 60fps motion blur, the worked clean-UI render used 240fps and averaged four consecutive samples per output frame:

```text
tmix=frames=4:weights='1 1 1 1',select='eq(mod(n,4),3)',setpts=N/(60*TB)
```

Stationary elements should remain crisp. Use the system/full FFmpeg build that supports those filters. Do not change output duration accidentally when downsampling. Native AE instead uses its native shutter/motion-blur settings; do not imply it was the same browser blend.

## Final movie

Inspect metadata with ffprobe -v error -show_format -show_streams -of json output.mp4 and full decode with ffmpeg -v error -i output.mp4 -f null -. Inspect frame timestamps when required. Check:

- full decode succeeds;
- expected width/height/frame rate/frame count/duration;
- evenly spaced timestamps when constant fps is requested;
- expected audio stream count;
- no unintended black gaps;
- audio peaks and content where relevant; do not infer audible quality from a numeric level alone;
- brand colors in decoded frames if color fidelity matters, taking color space/range and antialiasing into account.

Never label an AAC preview sample-identical to PCM. The worked WAV section was compared sample-for-sample to the source; the MP4's AAC stream is a compressed preview of that unchanged edit.

## Visual review

Inspect a contact sheet, frame pairs around cuts, and a short action strip. A static sheet can catch clipping or missing assets, not prove motion feels good. If available and useful, a fresh reviewer can inspect the brief and frames; label its scope. Fix material issues before exporting again.

## Handoff

Deliver the requested combination of MP4, silent overlay, AEP/code source, media dependencies and instructions. Keep final projects separate from checkpoint copies. State font substitutions, raster assets and unperformed checks. Do not claim the entire editable project is vector if it includes a report screenshot.

When sharing a recipe publicly, exclude private source media, absolute personal paths, caches, binary checkpoints and proprietary fonts. A generic runnable placeholder is useful only if visibly identified as a placeholder.
