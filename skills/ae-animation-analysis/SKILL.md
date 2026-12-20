---
name: ae-animation-analysis
description: Analyze an open Adobe After Effects project through an MCP/ExtendScript bridge, including every animated property, camera rig, shape layer, mask, transform, effect, timing relationship, and compositing role.
metadata:
  short-description: Reverse-engineer AE animation structure and keyframes
---

# After Effects animation analysis

Use this skill when the user asks how an open After Effects project is made, especially when they want keyframes, camera movement, shape layers, transforms, masks, effects, or a complete technical breakdown.

## Outcome

Produce an evidence-based reconstruction of the project. Distinguish facts read from After Effects from interpretation. Cover every composition in scope and every animated property, not only the currently selected layer.

## Evidence collection

Use the available MCP bridge or ExtendScript command file. Confirm the bridge's actual command/result paths before sending commands; `Folder.myDocuments` may resolve to a OneDrive Documents folder.

Collect:

- project path/state, item counts, folders, footage, solids, and compositions;
- composition dimensions, duration, frame rate, renderer, and layer order;
- each layer's name, type, source, 2D/3D state, parent, enabled/locked state, in/out points, start time, blend mode, track matte, and masks;
- every animated property under Transform, Contents, Masks, Effects, and Camera Options;
- every keyframe's time, value, interpolation metadata, and expression state;
- shape-layer groups, paths, fills, strokes, trim paths, repeater settings, and animated `Start`/`End`/opacity values;
- camera properties, camera parent chain, point of interest, zoom, orientation, and whether motion is actually delegated to a parent null;
- precomposition relationships and repeated template comps;
- effects and their animated parameters;
- audio and transition timing.

Do not assume the visible Camera layer contains the camera motion. Inspect its parent chain and the parent's transform properties. A common pattern is a static camera parented to a heavily animated 3D null.

## Keyframe analysis

For each animated property:

1. Report the complete ordered keyframe list or a compact equivalent that preserves every time/value pair.
2. Identify holds, abrupt changes, ramps, reversals, repeated motifs, and neutral-return points.
3. Group adjacent keys into motion phrases, but never discard the raw keyframe evidence.
4. Convert times into both seconds and composition timecode when useful.
5. Explain the layer-level purpose: entrance, exit, reveal, emphasis, camera move, transition, loop, or correction.
6. State interpolation from the inspected metadata. Do not call a keyframe eased, linear, or held unless the data supports it.
7. Check for expressions separately; keyframes and expressions can coexist.

For transforms, analyze Position, Scale, Orientation, X/Y/Z Rotation, Anchor Point, and Opacity independently before explaining their combined visual result. Note whether Position is separated into dimensions.

## Shape-layer analysis

Treat shape layers as procedural graphic systems, not generic layers. For every shape layer, explain:

- group hierarchy and path type;
- fill/stroke colors and opacity;
- path size/position/roundness where available;
- trim paths, repeaters, or other operators;
- whether animation is on the shape itself, on a group transform, or on the layer transform;
- whether `Start`/`End` creates a reveal, wipe, line draw, or matte;
- whether opacity creates a pulse, flicker, fade, or compositing switch;
- which footage, precomp, or mask the shape appears to control.

## Camera and 3D analysis

Explain the 3D scene as a rig:

- camera type and zoom;
- camera parent chain;
- null/controller transforms;
- 3D precomps and their spatial role;
- background/grid planes;
- depth or parallax evidence;
- global versus local motion.

When a camera is parented to a null, report the null's keyframes as camera animation while clearly identifying that the camera layer itself is not animated directly.

## Compositing analysis

Map layer order to visual function. Explain how adjustment layers, masks, blending modes, fades, light leaks, blur, glow, grids, and nested comps combine. Identify duplicated precomps as reusable templates and explain what variation their duplication provides.

## Transition and handoff analysis

Explicitly analyze how one element leaves and the next enters. For every cut or transition window:

- identify the outgoing and incoming layers/precomps;
- compare their exact in/out points and overlap duration;
- list opacity, Position, Scale, Rotation, mask-path, shape `Start`/`End`, and effect keys inside the overlap;
- determine whether the handoff is a hard cut, opacity crossfade, fade-to-black, wipe, masked reveal, slide/pan, zoom, rotation, glitch, light leak, or a compound transition;
- identify which layer is visually on top and whether a blending mode or track matte changes the result;
- describe the sequence in temporal order: outgoing state, transition trigger, overlap behavior, incoming reveal, and settled state;
- connect any transition precomp to its source template and note whether it is duplicated, retimed, reversed, or parameterized;
- report hidden gaps, short overlaps, and transition timing offsets instead of assuming the layers meet exactly.

Use a transition table with columns such as `time window`, `outgoing`, `incoming`, `mechanism`, `key properties`, `overlap`, and `visual interpretation`. A transition is not fully explained by naming a fade layer: inspect the underlying opacity, masks, shape operators, and camera/null movement that make the handoff visible.

## Deliverable format

Use this order:

1. Executive summary of the construction method.
2. Composition and precomp map.
3. Complete camera/parent-rig analysis.
4. Per-composition layer and keyframe inventory.
5. Shape-layer and mask analysis.
6. Transform and timing motifs.
7. Effects, blending, and compositing explanation.
8. Evidence versus inference and any limitations.

For large inventories, put the exhaustive keyframe tables in a supporting report or JSON artifact and keep the narrative readable. Never claim “every keyframe” when only selected layers or the active composition were inspected.

## Current project reference

The inspected project used a 1920×1080, 29.97 fps master comp. Its visible `Camera 1` was parented to `Null 1`; the null carried 111 keys each on Position, Scale, X Rotation, and Y Rotation. `Segment - 6` contained 74 layers and 22 shape layers; `Segment - 7` contained 37 layers and 8 shape layers. Local segment animation primarily used Position, Scale, Opacity, mask paths, and shape `Start`/`End` properties, while the null supplied global camera motion.