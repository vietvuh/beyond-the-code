# AGENTS.md

Instructions for AI agents and human contributors working in this repository.

## Project

A knowledge-sharing project, **Beyond the Code**, about the soft skills a software engineer needs to grow from fresher to Engineering Manager, Solution Architect or CTO. It is shared as a talk and as a series of articles. This is a content repository: Markdown, diagrams and slide exports. There is no application code, build or test suite.

The six skills, always in this order:

1. Communication and Presentation
2. Problem Solving and Troubleshooting
3. Time Management
4. Adaptability and Flexibility
5. Teamwork
6. Leadership

## Folder layout

```
beyond-the-code/
├── README.md            # abstract, audience, agenda
├── AGENTS.md            # this file
├── stories/             # personal stories and experiences
├── slides/              # deck exports (pdf/pptx)
├── notes/               # speaker notes per section
│   ├── 01-communication-presentation.md
│   ├── 02-problem-solving-troubleshooting.md
│   ├── 03-time-management.md
│   ├── 04-adaptability-flexibility.md
│   ├── 05-teamwork.md
│   └── 06-leadership.md
├── articles/            # the talk as a written series
│   └── README.md        # article index and status
├── diagrams/            # career ladder, skill matrix (.drawio)
├── assets/              # images, examples, attachment resources
└── references/          # books, articles, links
```

## Where things go

| You have | Put it in |
|---|---|
| A personal story or experience | `stories/` |
| Talking points, exercises | `notes/` |
| A written article | `articles/` |
| A career ladder, skill matrix or flow | `diagrams/` |
| An image, example or handout | `assets/` |
| A book, article or link | `references/reading-list.md` |
| An exported deck | `slides/` |

`notes/` is the source of truth for content. Change the note first, then update the slides and articles to match.

## Writing style

- Plain English with short sentences. Many readers are not native speakers.
- Address the listener as "you".
- Use concrete engineering examples: code review, production incident, sprint planning, design review.
- One idea per slide.
- Explain an acronym the first time you use it.

## Note file template

Every file in `notes/` uses these headings, in this order:

```markdown
# NN · Skill name

**Time:** N min

## Key message
## How it changes with your level
## Talking points
## Story to tell
## Try this week
## References
```

The level table uses these rows: Fresher / Junior, Mid / Senior, Tech Lead, Engineering Manager, Solution Architect, CTO.

## Articles

- One article per file, named like its note: `articles/01-communication-presentation.md`. The introduction is `00-career-paths.md`.
- An article is prose, not a copy of the note's bullet points. A reader must understand it without the talk.
- Structure: title, a short opening with a concrete situation, the main idea, how it changes with your level, something to try, references.
- Aim for 800 to 1,200 words.
- Keep the article index in `articles/README.md` up to date.
- The rules below on sources, stories and privacy apply to articles too.

## File naming

- Lowercase words joined by hyphens: `skill-matrix.drawio`, `incident-timeline.png`.
- Notes keep their two-digit prefix.
- Slide exports carry the date: `beyond-the-code-YYYY-MM-DD.pdf`.

## Diagrams

- Keep the editable `.drawio` source in `diagrams/`.
- Export a PNG or SVG with the same base name to `assets/` when a slide or note needs it.

## Rules

- When you change section timing, update both the agenda in `README.md` and the `**Time:**` line in the note. The total stays 60 minutes.
- Do not invent quotes, statistics or research findings. Cite the source in `references/reading-list.md`, or leave the claim out.
- Do not invent personal stories for the speaker. Leave the prompt under "Story to tell" until the speaker fills it in.
- Anonymise real stories: no colleague, customer or company names, and no confidential incident details.
- Only add images and documents you have the right to share. Record the source next to the file or in the reading list.
