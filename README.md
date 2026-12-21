# Editorial Cut Craft

An agent skill that teaches an AI agent how a video edit should feel across each cut, not only how to render it. Use it to plan a cut sheet, fix a rough cut that feels flat or choppy, or check a film before export.

It is tool-agnostic. It pairs with execution skills such as HyperFrames, Remotion or `video-use`, and works on its own for DaVinci Resolve, Premiere Pro, After Effects or FFmpeg.

## What it covers

- **24 craft rules (R01–R24)** in four groups: pacing and story, motion and optics, sound design and audio bridges, launch scripts and composite craft. Each rule says why it works, what breaks without it, and when to skip it.
- **Four passes** for planning a new edit, fixing a rough cut, or auditing before export.
- **A cut-sheet schema** to write before cutting or keyframing.
- **Rule precedence** for when two rules conflict, for example a deadpan dry cut against a reverb tail.
- **A symptom triage table**: from "the montage feels slow" or "the edit dies without music" to the rule and the first move.
- **A Pass 4 pre-export gate** with `ffmpeg` checks an agent can run without eyes or ears: a muted 2-second contact sheet, loudness and silence detection, an SFX-only RMS dump against beat times, and an accent-colour thumbnail.
- **Tool adapters** (`references/tool-adapters.md`): how the tricky rules are built in NLEs, HyperFrames, Remotion and FFmpeg, such as overlapping reverb tails, anti-click fades, two-half speed ramps and 3-frame flashes.

## Install

**Claude Code**

```
/plugin marketplace add Batu1-1an/editorial-cut-craft
/plugin install editorial-cut-craft@editorial-cut-craft
```

**Any agent that reads `SKILL.md` files** (Claude Code, Codex, Cursor, Gemini CLI and others), with the [`skills`](https://github.com/vercel-labs/skills) CLI:

```
npx skills add Batu1-1an/editorial-cut-craft
```

**By hand**: copy `skills/editorial-cut-craft/` into your agent's skills folder, for example `~/.claude/skills/editorial-cut-craft/`.

## Use

The agent loads the skill when the request fits its description. You can also name it:

- "Write a cut sheet for a 30-second launch film with a music drop at 13.5 s."
- "This rough cut feels flat and the transitions look cheap. Audit it with editorial-cut-craft and fix it."
- "Run the Pass 4 gate on `render.mp4` before export."

It is not meant for routine rendering, transcoding, transcription or trim-only requests.

## Layout

```
.claude-plugin/marketplace.json        Claude Code marketplace entry
skills/editorial-cut-craft/
  SKILL.md                             rules, passes, precedence, triage, gate
  references/tool-adapters.md          per-tool recipes and ffmpeg checks
  references/sources.md                sources behind each rule
```

## Sources

The rules are drawn from 22 public tutorials, breakdowns and posts by editors and studios, and from a frame-by-frame study of one launch film. `references/sources.md` lists each one with its link, timestamp and what was checked. The skill summarises and links to these works; it does not copy them, and their rights stay with their creators.

## License

[MIT](LICENSE)
