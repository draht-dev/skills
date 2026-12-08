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

| Skill | Description |
|-------|-------------|
| [`11-image-and-video`](skills/11-image-and-video) | Generate images and videos from text prompts and reference media using the ElevenLabs Image & Video API (flows). Image-to-video pipelines, mask edits, lip-sync, polling and webhook collection. Requires `ELEVENLABS_API_KEY` (Pro plan or above). |
| [`hackathon-radar`](skills/hackathon-radar) | Find new hackathons a user can join, online or in person within train reach, filtered by themes, deduplicated against past reports, with dates, deadlines, prizes and travel time. Configurable regions, themes, sources and output language. Never registers the user. |

## Layout

Each skill lives in `skills/<name>/` with a `SKILL.md` entrypoint and optional `references/` for deeper documentation. The folder name is the install identifier and matches the `name` in the frontmatter. The `11` in `11-image-and-video` is short for ElevenLabs, not a numbering scheme.

## License

MIT — see [LICENSE](LICENSE). Individual skills may carry their own license notes in their `SKILL.md` frontmatter.
