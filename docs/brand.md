# Artificicy visual system

Artificicy explains AI in a way that feels clear, achievable and useful. The visual language supports the explanation; it should not compete with the voice.

## Color

The user-provided brand palette is encoded in `brand/tokens.json`:

| Role | Color | Use |
|---|---|---|
| Base | Pearl `#F5F5F3` | Dominant backgrounds, canvas, covers |
| Text | Charcoal Navy `#111827` | Headlines, labels, numbers |
| Highlight | Electric Blue `#315CFF` | Key words, selected controls, signature emphasis |
| Detail | Sky Blue `#59C7FF` | Secondary lines, icons and accents |
| Situational | Urgency Red `#FF5B5B` | Only relevant NEW/FREE/urgency moments; not a default accent |

Pearl generally dominates. Do not distribute all five colors equally. Earlier experiments used `#002FDD` and `#FEFFFF`; the later supplied palette superseded that experiment. Blue shades/tints were allowed for dimensional rendering, but this does not justify adding unnecessary gradients to UI chrome. Original third-party logos are an explicit exception when the user requests their actual identity/colors.

## Type and icons

- Use a clean UI sans serif. Geist was used in the code version. Segoe UI/Semibold was the tested native Windows AE fallback. Check installed fonts and disclose substitutions.
- Use one consistent line-icon family. Lucide was used. Keep stroke weight consistent when scaling; `absoluteStrokeWidth` is useful in React.
- Use real product screens and official logos when relevant. Never label a hand-drawn approximation as an original Google Drive icon.
- Keep emphasis copy short; do not automatically burn the whole narration as captions.
- At 1080p, start near 24-30px for UI supporting text and 34px+ for primary UI labels, then check the actual delivery size. These are starting points, not guarantees of legibility.

## Motion

Prefer clean surfaces, deliberate interaction, small perspective changes, and critically damped arrivals. Position changes should settle. Avoid the initial rejected look: glossy bevelled icon cubes, excessive floating, volumetric mascot styling, glows and decorative orbit rings.

Show the work: input -> agent/tool -> useful output. A task becoming a report is more relevant than abstract AI particles. Keep one focal action at a time. Stationary objects can be the right choice: in the approved opening the document and original Drive icon remain fixed while the agent looks left-to-right and the connecting lines draw.

The user preferred a simple round blue agent over a chip-shaped redesign. That is a worked-example preference, not a rule requiring every future video to use a smiling face. If a mascot is used, keep it minimal and make its motion read as attention, not random bobbing.

## Reference interpretation

Borrow a reference's motion grammar, icon treatment and hierarchy. Do not inherit an unrelated Spotify script, a square aspect ratio, music-only audio, or a loop ending when the user is making a narrated YouTube tutorial. Preserve the actual brief.
