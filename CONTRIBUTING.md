# Contributing to ARA 2709 — Habitat Guardian · Mammals

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for guarding mammal habitats.

## Principles
- **Local-first:** no accounts, no tracking, no server dependency. User data stays on the device.
- **i18n parity:** every user-facing string must exist in English, Portuguese (pt-BR) and Spanish. Update `README.md`, `README.pt-BR.md` and `README.es.md` together.
- **Habitat first:** preserve threat, severity and restoration tracking; never encourage publishing precise locations of sensitive species or confronting people over illegal activity.
- **Accessibility:** keep keyboard navigation, labels and contrast intact.

## Development
1. Open `index.html` in a browser — no build step is required.
2. Make focused changes with clear commit messages.
3. Run the tests before submitting:

```bash
node tests/run.mjs
```

## Pull requests
Describe what changed, why, and how you tested it. Mention any new strings and confirm all three languages were updated. Small, well-scoped pull requests are reviewed fastest.
