# HyperFrames Documentary Kit

**A production kit for making long-form, documentary-style videos with [HyperFrames](https://github.com/heygen-com/hyperframes) — the open-source "write HTML, render video" engine built for agents.**

Most HyperFrames examples target short-form social video: kinetic type, hype cuts, a graphic every few seconds. This kit is the opposite grammar — the one used for BBC/Netflix-style documentaries at **1920×1080 (16:9), 8+ minutes**:

- Real footage in short, professionally framed bursts — never generated footage passed off as archive
- Measured narration at **135–150 wpm**, with the edit carrying the story
- Serif plates for names, dates, stats and quotes — not word-synced caption plates
- Source / evidence cards instead of chat cards
- Title and press plates instead of magazine-cover treatments
- Kinetics capped at the title + 4–6 hero words per film
- One HyperFrames composition **per chapter**, so a 10-minute film is 5–8 recoverable renders
- Mastered to **−14 LUFS / −1.5 dBTP**, delivered at full quality

Battle-tested on real published documentaries (sports history, true crime, biography) produced end-to-end with AI agents.

## What's inside

| Path | What it is |
|---|---|
| `prompts/DOCUMENTARY_PROMPT_1920x1080.md` | The full production prompt. Give it to your coding/production agent (Claude Code, etc.) with a topic or existing footage — it covers setup, footage audit, scripting, composition rules, sound, mastering and QC. |
| `examples/motogp-documentary-command.md` | A worked example: the short and long command templates used to commission a documentary edit, with a filled-in example. |
| `templates/` | Starter HyperFrames compositions: a title plate, a serif name/date lower-third plate, and an evidence/source card — 1920×1080, timed, ready to adapt. |
| `docs/WORKFLOW.md` | The staged workflow that keeps quality up: approval package → 60–90s treated cold-open sample → full film, chapter by chapter. |

## Quick start

1. Install HyperFrames per its own README (Node 20+, FFmpeg 6+, the `hyperframes` CLI).
2. Copy `prompts/DOCUMENTARY_PROMPT_1920x1080.md` into your agent session along with your brief:
   > "Edit my documentary: [topic]. Source: [link/file]. Follow the documentary prompt."
3. Work the stages in `docs/WORKFLOW.md` — don't render a full film from an unapproved script.
4. Start each chapter's composition from the plates in `templates/` so typography stays consistent across the film.

## The rules that matter most

1. **Real footage first.** If a clip can't be obtained, flag the gap — never quietly substitute generated footage.
2. **Era accuracy is credibility.** Faces, uniforms, vehicles, signage and locations must match the year being narrated.
3. **Verify narration by transcription.** TTS mumbles and repeats lines; transcribe, compare word-for-word, fix before shipping.
4. **Attribute contested claims** — "according to investigators / sources", never as settled fact.
5. **Sample before scale.** One fully treated 60–90s cold open, approved, before the full render.

The full reasoning for every rule is in the prompt itself.

## Contributing

Contributions are welcome — new plates, chapter templates, workflow improvements, and reports from films you've shipped with the kit. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE). HyperFrames itself is Apache-2.0 and is *not* included in this repo; this kit is prompts, templates and workflow docs that build on it.

## Author

Created and maintained by **Saim Malik** — documentary video producer (MotoGP Circuit and other channels), from the production workflow behind dozens of long-form documentaries edited with HyperFrames and AI agents.
