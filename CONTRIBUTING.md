# Contributing to ARA 2695 — Mountaineer

Thanks for helping the Mountaineer (Climates theme) get better.

## Ground rules
- **Local-first:** the agent must keep working from a single `index.html`
  with no account, no tracking and no required network calls. Do not add
  analytics, remote fonts or third-party scripts.
- **i18n parity:** every user-facing string must exist in English,
  Português (pt-BR) and Español, with the same meaning and the same
  placeholders. Update `README.md`, `README.pt-BR.md` and `README.es.md`
  together, and keep `docs/guide.md` trilingual.
- **Specific, real content:** mountain/climate examples must be accurate
  (altitudes, lapse rates, exposure). No placeholder text.
- **Accessibility:** keep labels, focus order and contrast intact when
  touching the interface.

## Development
1. Clone the repository and open `index.html` in a browser — no build step.
2. Make your change in small, focused commits with clear messages.
3. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass. If you add a feature, extend `tests/run.mjs`
   with a check that would fail without it.
4. Verify the three languages manually: switch EN/PT/ES and confirm no
   string falls back or overflows its card.

## Pull requests
- Describe what changed and why, in English (PT/ES welcome too).
- Mention the test output (`node tests/run.mjs`) in the description.
- One topic per pull request; keep unrelated formatting out.

## Reporting issues
Include the inputs you used (altitude, face, season, wind, precipitation),
the language selected, your browser, and what you expected instead.
Never paste personal location history — it should stay on your device.
