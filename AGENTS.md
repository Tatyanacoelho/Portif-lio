# Project guidance

## Project context

- This repository contains a Hugo site using the PaperMod theme and targets GitHub Pages.
- The audience includes recruiters and professionals in governance, compliance, privacy, and cybersecurity.
- Portuguese (Brazil) is the primary language; keep English content faithful to the same facts.

## Content accuracy and privacy

- Use only facts confirmed by the author. Do not invent dates, credentials, responsibilities, metrics, or hands-on tool experience.
- Distinguish professional experience, transferable skills, interests, and learning goals.
- Do not imply that a course or full certificate is complete based only on a portfolio activity.
- Do not publish internal company or client information, credentials, proprietary system details, or personal data about third parties.
- Do not add a generic or invented LinkedIn URL, official course score, or assessment result.

## Hugo and publishing

- Edit site content in `content/`, configuration in `hugo.toml`, and project templates in `archetypes/`.
- Do not edit `themes/PaperMod/` or generated output in `public/`.
- Create new case studies as drafts with `hugo new --kind projeto projetos/<slug>/index.md`; review before setting `draft: false`.
- Keep internal links working beneath the GitHub Pages project base path.
- Initialize the theme with `git submodule update --init --recursive`.
- Validate changes with `hugo --gc --minify` and inspect generated pages and links.
- Do not publish drafts or describe planned work as completed.
