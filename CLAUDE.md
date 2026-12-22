# AI contributor instructions

This repository contains a public CV and technical portfolio. Treat the existing site and documents as production work.

## Working principles
- Read the relevant files in full before proposing or changing them.
- Preserve existing content, page structure, navigation, links, accessibility, responsive behaviour and working functionality unless the task explicitly requests a change.
- For visual work, inspect the actual HTML, CSS, animations and cascade. Avoid piling on duplicate CSS overrides or broad `!important` rules; update authoritative rules and remove obsolete conflicts where practical.
- Respect `prefers-reduced-motion`, semantic HTML, keyboard accessibility and mobile layouts.
- Keep public CV pages free of personal contact details and other identifying personal information.
- Do not add repository URLs or repository links to CV content.
- Do not invent project details, skills, qualifications, measurements or claims. Ask for clarification when a factual claim is not supported by the repository or the task.
- Make focused changes. Do not rewrite unrelated pages or files.

## Change management
- Work on a feature branch, never commit directly to `main`.
- Explain the files changed and why.
- Run available checks and report their actual results; do not claim visual verification unless browser rendering or screenshots were actually inspected.
- Prefer a pull request for review. Do not merge it unless explicitly instructed.
- If a request is ambiguous or potentially destructive, ask before proceeding.
- Never expose secrets, tokens or environment variables in comments, logs, commits or generated files.

## Portfolio thumbnail work
For the Projects and Skills pages, retain artwork that is already successful; improve only what is requested or demonstrably weak. Keep thumbnails vivid, legible, consistent and appropriately animated. Animations should be smooth and visible, not merely defined but overridden or disabled.
