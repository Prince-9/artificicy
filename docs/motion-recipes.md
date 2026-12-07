# Reusable motion recipes

Use the user's actual time ranges. The durations below describe the worked example, not a requirement for every video.

## Minimal agent: document -> agent -> Drive

Keep input document and original full-color Drive icon fixed on left/right. A small blue agent looks toward the document and then toward Drive. Draw the left line first, then the right, following the gaze. The approved version uses no moving documents, no status text, no progress bar and no head bobbing. Eye motion alone communicates attention.

In the 3.12-second example: left connection draws 0.25-1.15s; right 1.15-2.25s. Gaze transitions left-to-right about 0.65-2.2s. This is illustrative work, not evidence that a real external action occurred. The user preferred the round icon over a processor redesign; adapt mascot choice to a future brief.

Native route: one null for the agent, native shapes for face/eyes, child Position expressions for gaze, native Trim Paths for connections. Eye and line curves should share intentional timing. Do not attach input/output layers to the moving eye/head rig.

## Nodes first, connections second

1. Keep all existing icons and layout.
2. Reveal node tiles in a quick restrained stagger, approximately 90-100% scale and opacity; reveal paired glyphs in sync.
3. Begin drawing connectors only after their endpoint nodes are readable.
4. Use native Trim Paths; check actual path direction.
5. Finish within the original scene slot, leaving a short readable completed graph.

The five-node and fifteen-node examples fit into 4.95-6.24s and 6.24-8.12s respectively. Do not extend a graph because it has more nodes; shorten stagger intervals or animate branches in groups.

## Pretyped prompt -> send -> reply

The user prompt is already present. Cursor approaches the actual send control; button briefly compresses on click; outgoing message shifts into its sent position; only then the reply appears. Keep reply hidden before the send. Do not add a typing sequence if the user asked for pretyped text.

Example within 12.96-16s: click 13.75s, sent position around 14.12s, reply begins 14.65s. Reply copy was explicitly changed to “I will search them and save your report.” Preserve approved copy verbatim. Align cursor coordinates through the same camera projection as the UI.

## Toggle: gray off -> blue on

Use the same step response for the knob's X position and track color. Before the change the knob is left and the track is neutral gray. Afterward the knob is right and the track uses electric blue. A blue track with a left knob looked wrong and was corrected.

```javascript
function critical(t, at, omega) {
  var u = Math.max(0, t-at);
  return t < at ? 0 : 1-(1+omega*u)*Math.exp(-omega*u);
}
```

For multiple target changes, sum each target delta times its step response. This remains a function of absolute time and can be sought out of order. Use current brand colors, not a hardcoded accent from another channel.

## Segmented controls

The indicator slides between segments, with independent text/icon color changes. Check selected icon contrast as well as label contrast. Keep segment widths stable. Cursor clicks land on the visible projected button, not its untransformed layout position.

## Camera

Use a small yaw/pitch for spatial depth and a dolly toward the meaningful action, then settle. In a clean UI film, this does not require turning every icon into a glossy 3D object. Text is front-facing for important holds and the final handoff. In AE, decide whether a scene uses the master camera or its own camera before parenting/collapsing it.

## Avoid automatic embellishment

Do not add click rings, glows, particles, random loops, bouncing labels, progress bars or extra UI just because animation seems static. Show a meaningful action first. When a user removes an effect, retain that choice in later revisions.
