# CLAUDE.md — logr-shared

Reference repo for brand, design tokens, components, and shared assets used across `logr-app`, `logr-pub`, and `logr-web`. The substantive content — brand rules, A11y constraints, component inventory — lives in [README.md](README.md). Read it before touching anything visual. This file is the agent-oriented orientation.

## Role in the workspace

- **logr-shared is a reference repo, not a runtime dependency.** Consumers copy what they need; there's no `composer require` or `npm install`. Edits here propagate when humans/agents pull them into each consumer.
- **Source of truth** for: brand colors (`brand.json`), Tailwind theme (`tailwind.snippet.css`), brand + A11y rules (README), reusable HTML/SVG components (`components/`), shared assets (`assets/`), and speculative design work (`ideas/`).
- **Not the place for**: project-specific code, framework-version-coupled code, anything that can't be reasonably copy-pasted into a Blade or static HTML template.

## When to PR here vs locally

- **PR here when**: the change benefits two or more consumers, or it's a brand/design token update. Other projects then pick up the change on their own cadence.
- **PR locally when**: the change is genuinely project-specific (a page-level Livewire component, a one-off marketing block).
- **Hoisting rule**: if a local component starts looking generic, move it to `logr-shared/components/` in a separate PR, then update the local consumer to copy-from-here. Don't introduce a new brand color, font, or component shape outside `brand.json` and this repo.

## Working in this repo

- The README is authoritative for: brand colors, fonts, component inventory, A11y contrast rules. Edits to those rules belong here, not in consumer projects' CLAUDE.mds.
- New components: drop the HTML in `components/`, sibling CSS file if any, then document them in the README's "Structure" section.
- New speculative/exploratory work: `ideas/` — see its own README. Anything in `ideas/` is unstable and must not be copied for production use.
- No build step. No tests. No `package.json`. Keep it that way unless there's a hard need.

## Brand drift checks

When making UI changes in `logr-app`, `logr-pub`, or `logr-web`, diff against `brand.json` and the README brand rules before introducing new colors, fonts, or component shapes. If something already shipped is inconsistent with the rules here, fix it here first, then update consumers — not the other way around.

## Versioning

There is no version file. This repo's "release" is the commit that lands on `main`. Consumers pull on their own cadence. If a change is breaking (e.g., a color hex changes), call it out in the commit message so consumers know they need to re-sync.
