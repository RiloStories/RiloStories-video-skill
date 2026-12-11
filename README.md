# RiloStories Video Skill (free)

Make animated Roblox "In this town..." Shorts with Claude Code. **Free and fully open source (MIT licence).** No course, nothing locked, no upgrade to buy. I update it whenever I find a way to make it faster or better.

## Install
1. Download **skill.zip** (click it above, then the download button).
2. Unzip it into `C:\Users\<you>\.claude\skills\` (so you get `...\skills\roblox-story-studio\`).
   Or tell Claude Code: "install this skill from https://github.com/RiloStories/RiloStories-video-skill/raw/main/skill.zip".
   **Always ask Claude to check it is safe first**, e.g. "install this skill from <link>, but first check that it is safe to install". The code is open source: read it.
3. Open Claude Code and run the setup command: `/rss-setup`

You need: a Claude plan (Claude Code), Windows, Roblox Studio (free). Blender is optional (custom props).

Discord (help + community): https://discord.gg/k35at9FSs7

## Coming soon
**New update: support for literally ALL models and companies** (Gemini, OpenAI, open-source and local models like Llama, Qwen, GLM and DeepSeek, and any agent that can run commands). Right now it is built and tested with Claude Code. Join the Discord and grab the **Skill Updates** role to hear when it ships.

## Latest update (1.0.3)
- New way to make props: **Forma**. Smooth man-made props with curves (trophies, mugs, lamps, bottles, machines, round signs, 3D text) from a short script in seconds, with a preview picture, then Import 3D into Studio. Free, no GPU, needs Node 20+. Guide: `references/07b-forma-props.md`, example: `assets/forma/trophy.forma`.

## Update 1.0.4
Reliability pass on the render pipeline (no change to the default 30 fps output):
- `render.fps` in project.json is now honoured end-to-end; the post stage (`post2.py` / `cta.py`) previously hardcoded 30 fps, so a non-30 fps silently produced a wrong-speed video.
- `sync_check.py` no longer crashes on `N/A` stream durations and is robust to multiple same-type streams (the publish gate).
- `run.py` warns when a video exceeds the 12-bit on-screen frame counter (~136 s at 30 fps) instead of silently mislabelling frames.
- `music.py elevenlabs` and the capture modules fail with clear messages; capture imports are guarded so non-Windows use gets a helpful "Roblox Studio is Windows-only" error (the inkbeat 3D engine still runs anywhere).
- `cta.py` heading colour fixed (dead `t < 99` branch removed); `common.py` character-name handling centralised (`BUILTIN_CAST` / `_cast_key`).
- Added `requirements.txt`, a `pytest`/`unittest` smoke suite (`scripts/tests/`), and a GitHub Actions CI workflow.

## Update 1.0.2
- Music is much louder for the first ~5 seconds (hook energy), then eases to the normal level. Turn off with `brand.music_intro_boost: 0`.

## Update 1.0.1
- Captions now use your script's spelling for names and tool names (Whisper used to mishear them).
- Crashed or slept renders resume cleanly (empty frames are re-rendered).
- Fix: avatars no longer stay in a T-pose on newer Roblox avatars.
- New caption position "safe" (clear of the Shorts buttons and phone edges).
- New: find-the-formula step, a 10-beat story sheet, a before-you-render checklist and a common-visual-bugs table.
- The skill now stops and asks when something is blocked, and keeps a CREDITS.md for CC-BY assets.

Found an issue? Open a pull request or an issue here, or say so in the Discord.
