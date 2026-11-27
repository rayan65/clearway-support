# Clearway support

The support and privacy pages for Clearway, served by GitHub Pages.

- `index.html` — the Support URL (App Store Guideline 1.5)
- `privacy.html` — the Privacy Policy URL (Guideline 5.1.1(i))

## Before this goes live

1. **Add the contact.** Both pages carry a `<!-- CONTACT: owner to supply -->` slot and
   neither has a contact method yet. Guideline 1.5 requires the Support URL to include an
   easy way to contact the developer, so publishing without it risks a review cycle.
2. **Check the effective date.** `privacy.html` says *Effective November 27, 2026*. It
   should be the date the page actually goes live.
3. **Turn on Pages** (Settings → Pages → Deploy from branch → `main` / root) and make the
   repository public. The URLs are then
   `https://rayan65.github.io/clearway-support/` and `.../privacy.html`.

The app links to the privacy URL from Settings, so the link is dead until step 3.

## Keeping it true

The policy describes version 1.0: no data collected, no network, no third-party code. That
is verified against the shipping binary rather than assumed — the 1.0 build links only
Apple system frameworks and stores everything in UserDefaults on the device.

Any version that adds advertising, analytics, an SDK or a network call makes this page
false. The policy promises a new one will be posted **before** such a version is released,
so the page is updated first and the release follows.
