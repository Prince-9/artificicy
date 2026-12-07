# Native After Effects method

## Establish current state

Use the installed bridge’s project inspection tools (inspect their schemas) or a read-only JSX probe. Record the open project's actual path, active comp, comp IDs, durations, frame rates, source links, layer enable/solo states, parent relationships and user edits. Names can duplicate; IDs and source links help identify the actual instance used by the master.

Keep one canonical output AEP path. Before changing a user's project, save to that agreed path, then copy the saved file to a separate checkpoint. Do not change unrelated project contents. Scripts should use `beginUndoGroup` / `endUndoGroup` with error handling; undo groups do not replace a saved checkpoint.

## Save-path invariant

```javascript
var canonicalPath = config.canonicalAep; // immutable string
app.project.save(new File(canonicalPath));
if (!new File(canonicalPath).copy(config.checkpointAep)) {
  throw Error('Checkpoint copy failed');
}
// ... edits ...
app.project.save(new File(canonicalPath));
if (app.project.file.fsName !== new File(canonicalPath).fsName) {
  throw Error('Saved the wrong project path');
}
```

The case study exposed a real failure: checkpoint Save As operations left AE editing/saving a checkpoint while Premiere linked the deliverable. Do not capture a mutable `app.project.file` object and assume it remains a stable output target across Save As. Use a fresh `File` from an explicit canonical path string and read the actual path back after saving.

## Composition architecture

```text
MASTER (delivery dimensions, duration, fps)
  CURSOR (optional editable vector)
  numbered UI state precomps (fixed in/out ranges)
  CAMERA - NATIVE 3D DOLLY
  MORPHING UI SURFACE (native rounded-rectangle shape)
  UI_STAGE (3D null, anchor zeroed before parenting)
  background
  ORIGINAL VOICEOVER (unprocessed, usually locked)
```

State precomps contain editable text, native shape paths and declared image assets. Zero a new origin null's anchor before parenting, and verify local coordinates afterward. Changing a parent's existing transform can otherwise bake offsets into children.

## 3D camera inheritance

There are two valid arrangements; choose intentionally:

1. **Shared master camera:** precomp is 3D, collapsed transformations enabled, and native child layers/origin are 3D where needed. Validate that text scales with the surface, not independently of it.
2. **Self-contained precomp camera:** disable collapsed transformations on its master instance; make the instance 2D, unparent it from the master camera rig and reset its transform to centered 100%. The nested comp renders through its own camera. Hide a superseded master backing panel during that slot if appropriate.

Collapse Transformations can cause a master camera to override the look the user created inside a precomp. This was the cause of a real mismatch in the brand scene. Compare **the same source time** in both views before fixing.

## Time mapping

Source time is normally `masterTime - layer.startTime` (subject to stretch/remapping). A 10-second recording at local 0 disappears if the master displays its precomp at source time 30.12. Either:

- use global-time state comps intentionally, aligning inner footage to their global range; or
- use local-time precomps, setting the master instance startTime to the scene's master start and keeping inner footage at local 0.

Do not mix the two. Shifting `startTime` can shift existing layer keyframes. Inspect/rebuild opacity keys or expressions afterward; a correctly timed layer with shifted opacity can still be invisible.

## Native elements

- Text: `TextDocument`, installed PostScript font names, correct baseline/source rectangle alignment. Center using `sourceRectAtTime`, not a guessed fraction of font size.
- Rectangles: native `ADBE Vector Shape - Rect`, size and roundness. Fill/stroke are separate native graphics.
- Icons: normalize SVG relative/arc/shorthand commands into vertices and Bezier tangents. Preserve closed/open paths and consistent stroke caps/joins. Use official imagery for third-party logos where required.
- Lines: shape paths with native `ADBE Vector Filter - Trim`; animate End from 0 to 100. Keep path direction left-to-right when that is the intended draw direction.
- Camera: real AE camera plus a 3D stage/orientation hierarchy. Bake deterministic frame-driven paths to native keyframes or use understandable expressions. Avoid excessive camera rotation.
- Report: an actual linked image is acceptable; identify it as a raster asset instead of pretending its contents are vector-editable.

## API pitfalls encountered

- Adding properties to an indexed AE property group can invalidate earlier property handles. Reacquire the rectangle/path after adding fills/strokes before setting expressions.
- Unlock an audio layer before reordering it, then restore its locked state.
- AE's camera Point of Interest uses match name `ADBE Anchor Point`. It can be hidden depending on auto-orientation. Set the intended camera mode and inspect property availability first.
- Source Text expressions are not ordinary mutable `TextDocument` scripts. Use supported TextStyle expressions or native TextDocument keyframes for changing fill colors.
- Some ExtendScript environments lack `JSON.stringify`; provide a compatible serializer if a result wrapper needs JSON.
- Execution can be delayed by AE state. Poll a submitted job; blindly rerunning can create duplicate layers.

## Direct native invocation

```powershell
& "C:\Program Files\Adobe\Adobe After Effects 2027\Support Files\AfterFX.exe" -r "C:\path\build.jsx"
```

Use an explicitly discovered executable path and a normal local script file. Prefer the bridge for structured results and job IDs. This is native scripting, not Windows UI automation. The user may run a JSX manually through AE's script-file command if needed.

## Native validation

Save, read back the path, reopen the saved AEP when safe, inspect missing footage and expression errors, and render representative native PNGs. `CompItem.saveFrameToPng` was used successfully in AE 2027; it is an environment-dependent helper, so verify support in another version or use the native Render Queue. Restore any temporary resolution setting. A full final movie render is a separate step.
