---
name: build-prototype
description: Build a clickable single-file HTML prototype from brief.md. Use after frame-problem, or when asked to mock up or prototype a flow quickly.
---

# Build the prototype

## Steps
1. Read `brief.md`. If it's missing, run `frame-problem` first.
2. Copy `templates/prototype.html` to `prototype.html` in the working folder.
3. Build the first slice: the one screen that does the user's main job, with realistic fake data in the `DATA` object.
4. Open it and check it works. Tell me in one line what I can click.
5. Next slice only when I say so: an empty state, an error or exception, a second step.

## Rules
- One file. Tailwind from the CDN, plain JavaScript. No frameworks, no npm.
- Fake data must look real: names, amounts, dates, statuses.
- Show states that matter for trust: loading, empty, error, "needs review".
- Every button does something, even if it's a toast saying "would do X".
- Keep it calm and clean. White space over decoration.
