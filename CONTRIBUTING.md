# Contributing to ARA 2940 — Host · Shopping

Thank you for helping improve ARA 2940, a local-first, trilingual (EN/PT/ES) Host agent for Shopping and everyday hospitality. Small, focused changes are welcome: a clearer hosting checklist, a better aisle grouping, a translation fix, or a new scenario in `examples/scenarios.md`.

## Principles

- **Local-first:** no accounts, no servers, no tracking. User data (guest lists, budgets, dietary notes) stays in the browser. Do not add network calls, analytics or third-party assets.
- **Trilingual parity (i18n):** every user-facing string must exist in English, Portuguese (pt-BR) and Spanish. If you add or change a label in one language, update the other two in the same change — `README.md`, `README.pt-BR.md` and `README.es.md` must stay in sync.
- **Single-file app:** the agent lives in `index.html`. Keep it dependency-free and usable offline after first load.
- **Accessible hosting:** semantic HTML, visible focus, sufficient contrast, and lists that print cleanly for a trip to the shop.

## Development

1. Open `index.html` directly in a browser, or serve the folder with any static server.
2. Make your change in `index.html`, `docs/guide.md` or `examples/scenarios.md`.
3. Run the test suite before committing:

```bash
node tests/run.mjs
```

The tests check that required files exist, that the three READMEs are present, and that the page keeps its trilingual, local-first markers. CI runs the same command on every push and pull request.

## Pull requests

- Keep each pull request to one topic (for example, "add welcome-basket checklist" or "fix Spanish aisle names").
- Describe what a host gains from the change, in any of the three languages.
- Confirm `node tests/run.mjs` passes and mention any manual check (browser, language, print preview).
- Update `CHANGELOG.md` under "Unreleased" when behaviour changes.

## Translations

When editing strings, keep tone warm and practical — this agent helps people welcome guests without stress. Prefer everyday shopping vocabulary (aisle/corredor/pasillo, pantry/despensa/despensa) over literal translations, and keep quantities and units locale-aware.
