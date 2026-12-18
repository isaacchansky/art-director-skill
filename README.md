# Art Director

Two Claude skills for designing on Claude Design canvases: designs that don't look generic or AI-made, plus a memory of your own design rules that grows with feedback.

| Skill | What it does |
|---|---|
| [`art-director`](skills/art-director/SKILL.md) | Sets a direction (look, story shape, signature motion moment), composes the page, finishes it to measured rules, uses real images and finished copy, then checks its own work. It reads your design rules before every design. |
| [`art-director-learn`](skills/art-director-learn/SKILL.md) | At the end of a session, it collects your corrections, turns the lasting ones into rules with their reasons, and writes the approved ones to your notes folder. |

## What `art-director` covers

- **Direction.** A look you can name, a palette and type taken from the subject, and one dominant idea.
- **References.** Name sites or a mood board and it looks at each one, notes 2–4 signature moves, and combines moves from several into something new, without lifting layouts or words. Commercial typefaces get the nearest Google Fonts match. The references are listed with links on the canvas.
- **Story shapes** for multi-section pages: *what is / what could be*, *situation → complication → resolution*, *a person's arc*, or *kishōtenketsu* (no invented tension). See [`references/story.md`](skills/art-director/references/story.md).
- **Motion levels.** You pick *Quiet*, *Kinetic*, *Cinematic* or *Immersive*, which sets how many set pieces and interactions a page gets: from a small baseline up to a held signature moment, drag-to-scrub, cursor spotlights and scroll-scrubbed image sequences. Every level keeps keyboard, touch and static fallbacks, and scroll jacking is never allowed. See [`references/motion.md`](skills/art-director/references/motion.md).
- **Craft.** Measured rules for type, spacing, shadows, product views, charts and photographs. See [`references/craft.md`](skills/art-director/references/craft.md).
- **Copy.** Plain words with no placeholders; facts the brief doesn't give are filled with realistic samples and flagged in the handover. It also covers interface copy (buttons, errors, empty states) and the common tells of AI-written copy. See [`references/copy.md`](skills/art-director/references/copy.md).
- **States** for app screens: empty, loading, error, success and more, plus a worst-case data pass. See [`references/states.md`](skills/art-director/references/states.md).
- **Images.** It confirms its image plan with you first. It uses your own assets first, then free stock photos (Unsplash, Pexels) when they fit, then AI-generated images, with an optional "No AI for people or products".
- **Design systems.** It always asks before using one.

## Your design rules

Both skills read and write a **notes folder** of markdown files on your computer:

```
<your notes folder>/
├── general.md          rules for every project
├── clients/
│   ├── _template.md    blank form for a new client
│   └── <client>.md     rules for one client, project or topic
└── README.md
```

The folder can live anywhere and have any name. On first use, `art-director` looks for it. If it finds none, it offers to create one from [`skills/art-director/starter/`](skills/art-director/starter/). It then offers a one-line update to itself that remembers the location (the **Settings** line in `SKILL.md`).

When your feedback sounds like a lasting rule ("always…", "never…"), the skill asks whether to save it to the general rules, the project's rules, or neither.

## Install

- **Claude (claude.ai and the desktop app):** zip each folder in `skills/` so that `SKILL.md` sits inside it, then upload the zip as a skill.
- **Claude Code:** copy each folder in `skills/` into `~/.claude/skills/` (or into a project's `.claude/skills/`).

The notes folder needs the Claude desktop app open on the computer where it lives.

## Credits

Adapted from:

- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), MIT: [`LICENSE-taste-skill.txt`](skills/art-director/LICENSE-taste-skill.txt)
- [emilkowalski/skills](https://github.com/emilkowalski/skills), MIT: [`LICENSE-emil-skills.txt`](skills/art-director/LICENSE-emil-skills.txt)
- [ghaida/intent](https://github.com/ghaida/intent), CC0
