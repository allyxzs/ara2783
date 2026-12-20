# Contributing to ARA 2783 — Fauna Guide · Cats

Thanks for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent.

## Before you start
- Open `index.html` locally; no build step, account or network access is needed.
- Keep the local-first promise: no trackers, remote fonts, analytics or uploads of routes, sightings or guest data.
- Preserve i18n parity: strings and docs change in English, Portuguese and Spanish with identical fields.

## Tests
Run before every pull request:

```bash
node tests/run.mjs
```

All checks must pass. New guide fields (briefing, distance, accessibility) need coverage in all three languages.

## Pull requests
1. One topic per pull request, described as a guide would verify it on trail.
2. Update `CHANGELOG.md`, and `docs/guide.md` / `examples/scenarios.md` (EN/PT/ES) when behaviour changes.
3. Fictional routes only; never commit exact den or camera locations.

## Guiding standards
- Animal welfare first: distance, no baiting/calling, withdraw on stress signs.
- Safety and inclusion are features, not extras: briefings, exits, seated options.
