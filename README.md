# Clearway support

The support and privacy pages for Clearway, served by GitHub Pages.

- `index.html` — the Support URL (App Store Guideline 1.5)
- `privacy.html` — the Privacy Policy URL (Guideline 5.1.1(i))

## Where it lives

`https://rayan65.github.io/clearway-support/` and `.../privacy.html`, served by GitHub
Pages from `main` (root). Support questions arrive as issues on this repository.

## Keeping it true

The policy describes version 1.0: no data collected, no network, no third-party code. That
is verified against the shipping binary rather than assumed — the 1.0 build links only
Apple system frameworks and stores everything in UserDefaults on the device.

Any version that adds advertising, analytics, an SDK or a network call makes this page
false. The policy promises a new one will be posted **before** such a version is released,
so the page is updated first and the release follows.
