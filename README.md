# Social-Media-Creator

Portable social content creation instructions packaged for `Codex`, `Claude`, and `OpenClaw`.

Use this skill for brand-agnostic social content creation across YouTube, Instagram Reels, X/Twitter, Reddit, Quora, and LinkedIn. Trigger it for ideation, planning, writing, or multi-platform orchestration. It applies platform-specific structure, voice tuning, scoring, and end-to-end content workflow.

This repo was built from a `.skill` export and cleaned up for cross-platform reuse. The original export had duplicated frontmatter and incomplete content, so the version in this repo is a normalized, publishable starter.

## What it does

The skill helps an AI assistant:

- onboard a brand before writing
- generate ideas for multiple social platforms
- write platform-native drafts
- keep tone, audience, and CTA aligned to a clear goal

Supported content types:

- YouTube scripts
- Instagram Reel scripts
- X / Twitter threads
- Reddit posts
- Quora answers
- LinkedIn posts

## Repo layout

- `core/social-content-creator.md`: shared source of truth
- `codex/social-content-creator/`: installable Codex skill folder
- `claude/`: Claude-ready project instructions and optional prompt pack
- `openclaw/`: OpenClaw-ready system prompt
- `examples/`: sample user prompts
- `skill.json`: neutral metadata for tooling and indexing

## Install

### Codex

Copy `codex/social-content-creator` into your Codex skills directory, usually:

```text
~/.codex/skills/social-content-creator
```

### Claude

Paste `claude/PROJECT_INSTRUCTIONS.md` into Claude Project Instructions, or use `claude/SKILL_PROMPT.md` as a reusable prompt file.

### OpenClaw

Load `openclaw/SYSTEM_PROMPT.md` as the system prompt or role instructions for the agent.

## Notes

- No license file is included yet. Add one before publishing publicly if you want others to reuse it with clear terms.
- If you expand the workflow later, update `core/social-content-creator.md` first, then mirror those edits into the platform adapters.
