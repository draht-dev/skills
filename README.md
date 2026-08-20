# draht external skills

Curated external agent skills published by [draht](https://github.com/draht-dev), installable with the [`skills`](https://github.com/vercel-labs/skills) CLI into Claude Code, Codex, Cursor, OpenCode, and other supported agents.

## Install

Install a single skill:

```bash
npx skills add draht-dev/skills@11-image-and-video
```

Browse and pick interactively:

```bash
npx skills add draht-dev/skills
```

List what's available without installing:

```bash
npx skills add draht-dev/skills --list
```

## Skills

| # | Skill | Description |
|---|-------|-------------|
| 11 | [`11-image-and-video`](skills/11-image-and-video) | Generate images and videos from text prompts and reference media using the ElevenLabs Image & Video API (flows). Image-to-video pipelines, mask edits, lip-sync, polling and webhook collection. Requires `ELEVENLABS_API_KEY` (Pro plan or above). |

## Layout

Each skill lives in `skills/<nn>-<name>/` with a `SKILL.md` entrypoint and optional `references/` for deeper documentation. The numeric prefix is a stable catalog number and doubles as the install identifier.

## License

MIT — see [LICENSE](LICENSE). Individual skills may carry their own license notes in their `SKILL.md` frontmatter.
