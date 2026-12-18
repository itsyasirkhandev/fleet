# fleet

> *Note: This README is written by AI.*

Centralized repository for AI agent skills, `AGENTS.md` instructions, prompt workflows, and developer environment setup configurations.

## Skills

### PR & GitHub Workflows

Agent-agnostic PR workflow skills adapted from [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack) for use across Gemini and any coding agent:

| Skill | Description |
| --- | --- |
| [`babysit-pr`](skills/babysit-pr/SKILL.md) | Monitor a pull request through review and CI using `scripts/pr-wait.py`. |
| [`catch-up`](skills/catch-up/SKILL.md) | Get back into flow on an old branch or PR, or drop and clean it up if no longer needed. |
| [`file-pr`](skills/file-pr/SKILL.md) | File a concise, human-readable pull request with verification details. |
| [`full-send`](skills/full-send/SKILL.md) | Complete a coding task end-to-end unattended through PR creation, CI/review monitoring, and merge. |
| [`full-stop`](skills/full-stop/SKILL.md) | Complete a coding task end-to-end until the PR is ready to merge without merging it. |
| [`leaving-pr-comments`](skills/leaving-pr-comments/SKILL.md) | Format agent-authored GitHub PR comments with consistent attribution. |

### UI, Copy & Accessibility (Anti-Slop)

Design, copywriting, accessibility, and responsive layout skills from [`miqdadbadjuber/anti-slop`](https://github.com/miqdadbadjuber/anti-slop):

| Skill | Description |
| --- | --- |
| [`antislop`](skills/antislop/SKILL.md) | Core filter: rules, tiers, Delivery Gate, and liveliness for UI, copy, and code comments. |
| [`antislop-ui`](skills/antislop-ui/SKILL.md) | Layout, color, components, decoration, motion, structure, and performance for UI work. |
| [`antislop-copywriting`](skills/antislop-copywriting/SKILL.md) | Headlines, CTAs, tone, fake stats, anti-AI writing, and markdown hygiene. |
| [`antislop-human`](skills/antislop-human/SKILL.md) | Contrast, keyboard, focus, states, and accessibility affordances (includes contrast checker). |
| [`antislop-layoutmobile`](skills/antislop-layoutmobile/SKILL.md) | Responsive reflow across screen widths, breakpoints, grids, overflow, and tap targets. |

### Engineering, Testing & Verification

Agent-agnostic engineering and verification skills adapted from [`backnotprop/pstack`](https://github.com/backnotprop/pstack) (Cursor and Grok references removed):

| Skill | Description |
| --- | --- |
| [`typescript-best-practices`](skills/typescript-best-practices/SKILL.md) | Type-system discipline, discriminated unions, branded types, and boundary validation (`references/patterns.md`). |
| [`tdd`](skills/tdd/SKILL.md) | Focused failing-first regression testing workflow for bugs with cheap local test targets. |
| [`create-verification-skill`](skills/create-verification-skill/SKILL.md) | Generate a project-local verification skill and feature map that drives your app end-to-end. |
| [`maintain-verification-skill`](skills/maintain-verification-skill/SKILL.md) | Keep a project's verification skill and feature map honest via source + live passes. |
| [`how`](skills/how/SKILL.md) | Codebase architecture walkthroughs, runtime flow, and ownership/layering mental models. |
| [`why`](skills/why/SKILL.md) | Cited design rationale, decision history, and tradeoffs from commits and PR discussions. |

### Web Scraping & Search

| Skill | Description |
| --- | --- |
| [`decodo-web-scraping`](skills/decodo-web-scraping/SKILL.md) | Scrape web pages (Markdown/HTML), capture screenshots, run SERP searches, map URLs, and crawl sites with the Decodo CLI. |
