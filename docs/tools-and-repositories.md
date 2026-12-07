# Tools and repositories

## What actually built this project

| Tool | Actual role | Install / source |
|---|---|---|
| Codex / an equivalent coding agent | Analysis, code, JSX, orchestration, documentation | Your host client; this recipe is model-independent |
| After Effects 2027 | Final native editable AEP, shapes, text, camera, frame review | Adobe Creative Cloud; [scripts](https://helpx.adobe.com/after-effects/using/scripts.html) |
| Premiere Pro 2027 | Editing and Dynamic Link | Adobe Creative Cloud; same-major-version compatibility matters |
| AE MCP bridge | Project inspection in the session | [Dakkshin/after-effects-mcp](https://github.com/Dakkshin/after-effects-mcp); [installation and usage](ae-mcp-setup.md) |
| Native `AfterFX.exe -r` | Executed JSX directly in AE without Windows UI control | Comes with After Effects |
| Remotion | Earlier editable React composition, preview and frame rendering | [remotion-dev/remotion](https://github.com/remotion-dev/remotion), [docs](https://www.remotion.dev/docs) |
| Three.js / React Three Fiber / drei | Earlier 3D-object version; not needed for the final clean UI treatment | [mrdoob/three.js](https://github.com/mrdoob/three.js), [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber), [pmndrs/drei](https://github.com/pmndrs/drei) |
| Lucide | Standard line icons; SVG paths converted into native AE paths | [lucide-icons/lucide](https://github.com/lucide-icons/lucide), [React guide](https://lucide.dev/guide/react) |
| Geist / Fontsource | Browser typography; fonts loaded locally through npm | [vercel/geist-font](https://github.com/vercel/geist-font), [fontsource/fontsource](https://github.com/fontsource/fontsource) |
| Segoe UI | Installed-font fallback used in native AE | Supplied with the user's Windows installation, not redistributed here |
| svgpath | Normalized SVG arcs, relative commands and shorthand for AE conversion | [fontello/svgpath](https://github.com/fontello/svgpath) |
| FFmpeg / ffprobe | Metadata, proxies, stills, audio extraction/mux, temporal blending, validation | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg), [download](https://ffmpeg.org/download.html) |
| Python / NumPy / Pillow | Motion analysis, contact sheets, sample comparisons, tooling | [python/cpython](https://github.com/python/cpython), [numpy/numpy](https://github.com/numpy/numpy), [python-pillow/Pillow](https://github.com/python-pillow/Pillow) |
| faster-whisper | Local timestamped transcription of existing narration | [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) |
| uv | Repo-local Python/MCP environment | [astral-sh/uv](https://github.com/astral-sh/uv) |
| Git / GitHub CLI | Recipe versioning and publication | [git/git](https://github.com/git/git), [cli/cli](https://github.com/cli/cli) |

## Design skills and references

These informed decisions; they are not all render engines used for the final AE file.

- **Product Film:** [Rieranthony/product-film-skill](https://github.com/Rieranthony/product-film-skill). Installed as a Codex skill. Its own implementation is Remotion-oriented; its brand-first, minimal, meaningful-action guidance was adapted to native AE because the user explicitly requested AE.
- **Bang Motion:** [bangtutorial/bang-motion](https://github.com/bangtutorial/bang-motion). Used for anti-slide structure, object continuity, purposeful transitions and review guidance. The final deliverable was not a Bang Motion HTML render.
- **HyperFrames:** [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes), [site](https://hyperframes.heygen.com). Its motion/review guidance informed the work. The session's rendered outputs used Remotion and AE, not HyperFrames rendering.
- **Remotion skills:** [remotion-dev/skills](https://github.com/remotion-dev/skills). Optional official skills for code video.
- **Prompt Motion:** [prompt-motion.com](https://prompt-motion.com/). Reference library, not a required renderer or confirmed native Codex integration. The user's sample prompts supplied style references; their unrelated Spotify story/music/format did not replace the AI-agent brief.
- **Codex skill creation/installation:** [openai/skills](https://github.com/openai/skills). Used to package/install skill instructions.

### Product Film installation

Claude Code's repository-documented commands are:

```text
/plugin marketplace add Rieranthony/product-film-skill
/plugin install product-film@product-film-skill
```

Those are Claude Code commands, not commands to paste into PowerShell or assume Codex supports. For other hosts, install/copy `plugins/product-film/skills/product-film` from that repository into the host's skills directory with its references intact.

### Other optional installation examples

```powershell
npx -y skills@latest add remotion-dev/skills -g -y
npx hyperframes --help
```

Use upstream installation instructions for Bang Motion and HyperFrames. Do not guess marketplace names or install unrelated lookalikes. These optional skills are installed separately; their rendering engines are not required for the native AE route.

## Local Python options

```powershell
uv run --with numpy --with pillow python your_analysis.py
uv run --with faster-whisper python your_transcription.py
```

Local speech models may require a first-time download. Do not upload private footage to an external transcription service unless the user authorizes it. One encountered faster-whisper/PyAV compatibility error rejected `metadata_errors`; extracting 16kHz mono float32 samples with FFmpeg and passing the NumPy array avoided that decoder path. That is a compatibility workaround, not a universal requirement.

Do not install every optional tool for every task. The package keeps the recipes together while allowing the smallest working route.
