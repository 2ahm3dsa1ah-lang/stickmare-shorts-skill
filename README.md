# stickmare-shorts-skill

## Animation Engine Skill — Ahmed's Modified Edition

مهارة معدّلة لإنتاج فيديوهات أنيميشن قصيرة عمودية (9:16) بمحرك NoCodeHack، مع نظام قصة ومراقبة إنتاج وبوابة التزام صارمة.

## What's inside

- `animation-engine/SKILL.md` — the main skill.
- `animation-engine/references/ahmed-commands.md` — the governing commands file: five commands in order, approval stops, engine-only animation, production monitoring, and the compliance hard gate.
- `animation-engine/references/story-creation-ar.md` — story/hook/script system (Arabic).
- `animation-engine/references/commands-rick-merged-ar.md` — the five merged commands (Arabic).
- `animation-engine/references/work-system-ar.md` — work system and production-monitoring gate (Arabic).
- `compliance-review/SKILL.md` — independent read-only compliance reviewer. One blocker/major = FAIL; render and delivery are blocked until fixed and re-reviewed, or reported as an exact engine blocker.

## Requirements

- The original engine: https://github.com/nocodehack/animation-engine
- Python 3.10+, FFmpeg, OpenGL 3.3 GPU.
- ElevenLabs is optional and only used with the owner's explicit permission and account.

## Install

1. Clone the original engine and run its install (`install.ps1` on Windows, `bash install.sh` on macOS/Linux).
2. Copy `animation-engine/` and `compliance-review/` into your agent's skills folder (for example `~/.claude/skills/` or `~/.agents/skills/`), or keep them in the project root.
3. In Claude Code type `/animation-engine`, or in Codex say "use the animation-engine skill".

## Hard gate

Before any render or delivery, run:

```
Run compliance-review against ahmed-commands.md before any render or delivery. No option to deviate. One blocker/major = FAIL; render and delivery blocked until fixed and re-reviewed, or reported as an exact engine blocker.
```

## Credits

- Original engine and base skill: NoCodeHack (https://github.com/nocodehack/animation-engine).
- Story system additions, governing commands, monitoring gate, and compliance hard gate: Ahmed's modified edition.
- This package contains skill/instruction files only — no engine code, no API keys, no personal data.
