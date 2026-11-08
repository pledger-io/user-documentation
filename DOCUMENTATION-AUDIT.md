# Pledger.io documentation audit & task list

Audit date: 2026-11-03 (previous audit: 2026-07-04)
Stack: Hugo Extended 0.163.1 + [Hinode](https://gethinode.com/) (Go modules)

Use the checkboxes below to track progress. Tasks are grouped by priority.

---

## Current setup (reference)

| Area | State |
|------|-------|
| Generator | Hugo Extended + Hinode theme via Go modules |
| Content model | Diátaxis-inspired: Getting Started, How-To, Concepts, Architecture, Releases |
| Navigation | Top menu (`config/_default/menus/menus.en.toml`) + section sidebars (`data/*.yaml`) |
| Customization | Layout overrides, PlantUML shortcode, empty social footer |
| API docs | OpenAPI spec in `static/openapi/`, rendered via custom `openapi` layout |
| Build | `hugo --gc --minify`, CI builds + lychee internal link check, Azure SWA deploy |

---

## Done since previous audit

- [x] Tutorial screenshots restored (`create-user`, `first-accounts`, `catagorizing`, `data-model.png`)
- [x] Home hero CTA, copy, and section naming aligned with personal-finance positioning
- [x] Releases moved to top-level `/releases/` with per-major pages and generator script
- [x] CI: Hugo build pinned, lychee link check, Azure deploy, README added
- [x] OpenAPI reference page (interactive, bundled spec)
- [x] Empty how-to pages filled: importing, contracts, reports, saving goals, dashboard, rules, scheduling, profile & settings
- [x] Backend module table synced with `rest-application/docs/modules.md` (10 modules)
- [x] Camunda-era process pages removed (engine retired, see ADR-005)
- [x] Broken shell snippets fixed (docker/LLM line continuations, k8s mount paths)
- [x] `icon:name[]` AsciiDoc leftovers replaced in accounts/liabilities pages
- [x] Stale lychee image excludes removed (screenshots are on disk now)
- [x] Configuration env table corrected (labels, missing vars, `smtp` profile, AI options)

## P1 — High impact (next)

- [ ] Retake legacy-UI screenshots reused for importing, contracts, profile, reports pages (current UI is the React/PrimeReact shell)
- [ ] Delete remaining orphan assets in `static/images/` after deciding what to keep (legacy icons, BPMN sources, old screenshots)
- [ ] Verify `transaction-import.md` task/state names against the in-process import engine (`exporter` module)
- [ ] Fill or remove `getting-started/advanced/schedule-bills.md` draft (covered by `how-to/advanced/scheduling.md`)
- [ ] Enable `navigation.breadcrumb`, `navigation.search.modal`, docs page metadata, custom 404

## P2 — Medium term

- [ ] Release notes: replace private Jira links with GitHub issues/PRs (lychee currently excludes the Jira domain)
- [ ] Cross-links between Concepts and How-To pages
- [ ] Keep site architecture docs in sync with `rest-application/docs/` and `user-interface/docs/` when they change
- [ ] Windows installer table: publish newer builds or annotate that standalone lags releases

## P3 — Polish & long term

- [ ] Versioned docs tied to app releases
- [ ] i18n for the docs site if needed
- [ ] Hinode/theme maintenance (Dart Sass migration, deprecated Hugo APIs)

---

## Quick commands

```bash
hugo mod get                            # install theme modules
pwsh scripts/generate-releases.ps1      # generate release pages
pwsh scripts/bundle-openapi.ps1         # bundle OpenAPI spec
hugo server -D                          # local preview (includes drafts)
hugo --gc --minify                      # production build
```
