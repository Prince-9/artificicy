# Installation and first run

## Choose the route

- **Native AE + Premiere:** install licensed Adobe apps, Python + uv, then the separately installed upstream MCP bridge and Node.js.
- **Code-rendered video:** install Node.js LTS and FFmpeg, then scaffold a separate Remotion project.
- **Screen-recording edit analysis:** Python and FFmpeg/ffprobe. Transcription is optional.

## Windows prerequisites

Official downloads: [Node.js](https://nodejs.org/en/download), [Python](https://www.python.org/downloads/), [uv](https://docs.astral.sh/uv/getting-started/installation/), [Git](https://git-scm.com/downloads), [GitHub CLI](https://cli.github.com/), [FFmpeg](https://ffmpeg.org/download.html), [Adobe Creative Cloud](https://creativecloud.adobe.com/apps/download/creative-cloud).

If using WinGet, first confirm the package IDs on your machine. Typical commands are:

```powershell
winget search --id OpenJS.NodeJS.LTS
winget search --id Python.Python.3.12
winget search --id Astral.uv
winget search --id Gyan.FFmpeg
winget search --id Git.Git
winget search --id GitHub.cli
# Install the packages you actually need, for example:
winget install --exact --id OpenJS.NodeJS.LTS
winget install --exact --id Astral.uv
winget install --exact --id Gyan.FFmpeg
```

Open a fresh terminal after installation. Verify:

```powershell
python --version
uv --version
node --version
npm --version
ffmpeg -version
ffprobe -version
git --version
gh --version
```

Adobe apps are installed through Creative Cloud with the user's own license. Use compatible major versions of AE and Premiere for Dynamic Link. This package does not install or activate Adobe software.

## Use this guide

No dependencies are needed to read this repository. Clone it or give its URL to an agent and ask it to read AGENTS.md.

## AE bridge

Follow [upstream bridge installation and client setup](ae-mcp-setup.md), then [native AE methods](after-effects.md). No bridge code is bundled here.

## Code video

Follow [Remotion setup](https://www.remotion.dev/docs). Scaffold a separate production project with npx create-video@latest, enter its folder, install dependencies and run the scaffold's documented preview command. Keep all Remotion packages on the same exact version.

Optional production libraries: npm install lucide-react @fontsource/geist svgpath. Lucide supplies icons, Fontsource local fonts, and svgpath normalizes SVG paths. For a brief needing 3D, install three @react-three/fiber @react-three/drei in that separate project. These were not required for the final clean UI treatment.

## Analysis

Use uv run --with numpy --with pillow python your_analysis.py, or uv run --with faster-whisper python your_transcription.py with your own scripts. Follow the faster-whisper upstream README for model/transcription examples. Inspect media using ffprobe -v error -show_format -show_streams -of json input.mp4. Preserve approved narration.

## Skills

See [tool and skill links](tools-and-repositories.md) for Product Film, Bang Motion, HyperFrames and Remotion skills. Follow upstream instructions for your actual host; marketplace commands are not universal shell commands. To use Artificicy as a skill, install this repository root with your host's skill installer and keep SKILL.md with its supporting docs.
