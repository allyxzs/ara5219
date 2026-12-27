# Contributing to ARA 5219

ARA 5219 is a Curator for Metal Recycling: keep the keep/reject guidance practical, safe and honest about local rules.

- Keep everything trilingual: English, Português (Brasil) and Español, in that order.
- Stay local-first: data stays in the browser; no accounts, no tracking, no network calls for user data.
- Crystal is the core (`src/ara5219.cr`); `index.html` mirrors its logic.
- Before opening a pull request, run:

```sh
crystal spec
node tests/run.mjs
```

- Small, focused commits with clear messages are welcome.
