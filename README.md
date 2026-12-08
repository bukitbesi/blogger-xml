# The Bukit Besi — Blogger XML

Production engineering repository for the
[The Bukit Besi](https://www.thebukitbesi.com/) Blogger theme.

## Goals

- valid Blogger XML and Layout editor compatibility;
- mobile-first editorial web-app design;
- search, schema and social metadata without duplication;
- Core Web Vitals-focused rendering;
- AdSense-safe layout and rollback-first releases;
- progressive migration from legacy jQuery to vanilla JavaScript.

## Important files

- `blogger/archive/thebukitbesi-2026-12-08.xml` — archived snapshot. **Archived 8 Dec 2026.** The live theme's master copy is `asset/tbb.xml` in [`bukitbesi/xml`](https://github.com/bukitbesi/xml); install only from there. `blogger/archive/thebukitbesi-2026-12-08.xml` is a read-only snapshot of the live theme on that date, kept for history and for the checks in this repo.
- `blogger/backups/original-2026-07-23.xml` — immutable imported baseline
- `app/` — Sites visual reference
- `AGENTS.md` — mandatory engineering rules
- `docs/DEPLOYMENT.md` — test, release and rollback process
- `docs/THEME-CUSTOMIZATION.md` — font, logo and subscriber-widget controls
- `themes/tbb-lite/` — TBB Lite, an original free Blogger theme (CC BY 4.0), separate from the production theme

## Local checks

```bash
npm ci
npm run validate:blogger
npm run audit:blogger
npm run lint
```

## Release policy

Changes go through a feature branch and pull request. A passing repository check
does not prove that Blogger will accept or render every dynamic expression, so
every candidate must be restored to a non-production Blogger test blog before
production use.

Production restore, domain, robots, analytics and advertising changes always
require explicit owner approval.
