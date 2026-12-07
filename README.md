# 3dascii

[@mkagenius on X](https://x.com/mkagenius)

A coding-agent skill for making animated 3D scenes out of text. The browser output is a self-contained HTML file with one visible `<pre>`, not a canvas or a prerecorded video. Start with [SKILL.md](SKILL.md).

## Use it with a coding agent

**One-off (any agent):** Download `SKILL.md` into your project or attach it in chat. Ask the agent to read and follow it, then describe your scene. If the agent runs remotely, make sure the file is in its workspace; a private GitHub link alone won’t give it access.

**Install for a project:** Copy `SKILL.md` to the matching path in the project you want the agent to work on:

| Agent | Copy to | Invoke |
| --- | --- | --- |
| [Codex](https://developers.openai.com/blog/skills-agents-sdk) | `.agents/skills/ascii-scene-animation/SKILL.md` | Mention `$ascii-scene-animation` in your prompt. |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/ascii-scene-animation/SKILL.md` | Type `/ascii-scene-animation`, then describe your scene. |

Open a fresh session from the project directory if the skill doesn’t appear. The skill is a single Markdown file; there’s no package to install.

### Example prompt

> Read and follow SKILL.md. Make a 15-second 3D ASCII animation of a microVM booting, checkpointing, then forking into two branches. One branch fails and retries while the other keeps running. Deliver an offline HTML file with one visible `<pre>`, Play/Replay, and no external assets. Check that the fork reads clearly on a phone without explanatory labels.

## Credit

Inspired by [ChetasLua’s pelican.ride](https://github.com/ChetasLua/pelican-ride) ([live demo](https://chetaslua.github.io/pelican-ride/)). No original code or assets are bundled here.
