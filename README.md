# Roblox story shorts with Codex

An MIT-licensed Codex skill for making vertical Roblox story shorts in the style of the viral "In this town, ..." videos:
a narrator tells a strange little story, and real Roblox characters act it out in real Roblox places.

Codex drives Roblox Studio itself. It builds the places, dresses the characters, plans every camera move to the spoken words, renders the
video frame by frame and adds voice and captions. No AI video generator is involved: everything you see is real Roblox, made by code you own.

The skill is a foundation, not a template. Your story, your characters and your style stay your own.

## What you get instead of starting from zero
- **The traps, already solved.** About 75 problems that cost hours to find: flickering bodies, blurry characters, the camera inside a tree,
  captions out of sync, hidden scripts in free models, faces that render blocky, hair that silently disappears. Each with the fix.
- **Measured numbers instead of guesses.** What viral shorts of this kind had in common and what weak ones got wrong, measured frame by frame:
  the first 1.5 seconds, how many places, how the camera moves, how long a shot lasts, how loud, how fast the narrator talks.
- **A workflow that does not waste your time.** Story, voice, first place, your yes, then the rest. Built-in checks find problems before a
  30-minute render does, and token rules keep chats fast.
- **A style menu instead of one look.** Options for tone, world, faces, camera, captions, voice, graphics and sound. Pick what you like;
  everything you do not choose stays on tested defaults.

What it does **not** give you: ready-made code, characters or maps. It is knowledge: Codex writes your toolkit with you in the first
session (see below), guided step by step, with code for the spots where things silently go wrong.

## What you need
- [OpenAI Codex](https://developers.openai.com/codex)
- Roblox Studio with its built-in MCP server connected to Codex
  (Studio's Assistant settings, "MCP Servers"; see [Roblox's guide](https://create.roblox.com/docs/studio/mcp))
- Python 3.10+ and ffmpeg
- Tested on Windows.

## Install
Open this repository in a local Codex session to use the repo-scoped skill. To use it in an existing video project, copy the entire `.agents/skills/roblox-in-this-town/` folder (including references/) into that project's `.agents/skills/`, or into `~/.agents/skills/` for personal use. Restart Codex if the skill is not discovered.

Connect the official local Roblox Studio MCP server following [the setup guide](.agents/skills/roblox-in-this-town/references/codex_setup.md). Then invoke `$roblox-in-this-town` and describe your request. Start with a read-only connection check. The skill provides instructions, not a bundled renderer; Codex builds or reuses your local toolkit and tests it before production.


## What happens
**The first time (once):** Codex checks your setup and builds your own small toolkit in your project folder: the Studio connection,
place builders, characters, a face set, the camera, the render loop, voice, assembly and a quality report. You choose your style from the
menu and your channel's hero from a few options. This first session is long (expect several hours), but you only do it once.

**Every video:**
1. You bring the story. Codex shapes it into a script with the structure of the hits and changes nothing without your yes.
2. Voice: a free local text-to-speech voice, or your own recording. The spoken words become the clock of the whole video.
3. Codex plans and renders the **first place only** (5-15 s) and shows it to you.
4. After your yes, it does the rest, checks the finished video against measured numbers and shows it to you.

In the author's runs, once the toolkit existed, a 74 s video with 4 places took 30 minutes to the first approval and 76 minutes in total
(32 of them rendering). Use one fresh chat per video; long chats get slow and expensive.

## Good to know
- While frames render (15-35 minutes per video), Roblox Studio has to stay visible on screen; a covered window gives empty frames.
- The first session uses a lot of Codex usage; plan it for a day with room in your plan's limits.
- The free local voice and the word timing download their models on first use (a few hundred MB).
- In your place file, set `StarterPlayer > AvatarJointUpgrade` to Disabled once by hand (in the Properties window); code poses need it.

## What's inside
| File | What it is |
|---|---|
| [SKILL.md](.agents/skills/roblox-in-this-town/SKILL.md) | Principles, what is fixed and what is free, the workflow step by step, the time and token budget |
| [styles.md](.agents/skills/roblox-in-this-town/references/styles.md) | The style menu: options per area, marked tested / seen in hits / possible |
| [viral_patterns.md](.agents/skills/roblox-in-this-town/references/viral_patterns.md) | What viral shorts do and weak ones do not (story, hook, places, camera, look, cast, faces, captions, sound) |
| [story.md](.agents/skills/roblox-in-this-town/references/story.md) | Story structure, writing rules, the hook check |
| [directing.md](.agents/skills/roblox-in-this-town/references/directing.md) | Staging: how to show each sentence so it is funny, exciting, mysterious, eerie or warm, without changing the story |
| [camera_and_shots.md](.agents/skills/roblox-in-this-town/references/camera_and_shots.md) | Shot size per sentence, when to move and when to cut, distances, 9:16 framing, staging for the camera |
| [world_and_light.md](.agents/skills/roblox-in-this-town/references/world_and_light.md) | Building places from Creator Store kits safely, filling them with life, light per mood, colour |
| [characters_and_faces.md](.agents/skills/roblox-in-this-town/references/characters_and_faces.md) | Dressing characters by code, the hero and side characters, drawing your own face set, using faces well |
| [animation_and_effects.md](.agents/skills/roblox-in-this-town/references/animation_and_effects.md) | Animation, acting, props, flicker-free effects, comic stickers |
| [pipeline.md](.agents/skills/roblox-in-this-town/references/pipeline.md) | How the toolkit fits together, with code for the spots where things silently go wrong |
| [troubleshooting.md](.agents/skills/roblox-in-this-town/references/troubleshooting.md) | Every bug hit so far: what you see, why, what to do |
| [craft.md](.agents/skills/roblox-in-this-town/references/craft.md) | Film craft research with sources (cutting, moves, framing math, acting, light) |

## Fair play
- Use your own stories and characters. Never copy another channel's characters, videos or look one to one.
- Creator Store models often contain scripts: the workflow requires sanitizing and reviewing imported models before use.
- Nothing is uploaded or published without your explicit consent; never upload images you do not own.
- Add only music and sounds you have the rights to.

## Validation and safety
Use a local working copy of the intended Studio place, keep normal permission prompts, and do not expose MCP to the network. See [acceptance checks](.agents/skills/roblox-in-this-town/references/acceptance.md). The migration has not been live-tested in Studio. The author's historical sample measurements are guidance, not guarantees.

## License
MIT (see `LICENSE`). Roblox and Roblox Studio are trademarks of Roblox Corporation; this project is not affiliated with Roblox.
Roblox allows creators to make and monetize videos of Roblox content (check its current terms).
