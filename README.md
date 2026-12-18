# Boiaura website

Static site: landing page (`index.html`), privacy policy (`privacy.html`) and terms (`terms.html`).
No build step. Colours and fonts match the app.

## Before publishing

Replace the placeholders in `privacy.html` and `terms.html`:

- `[DEVELOPER NAME]`: your name or company
- `[CONTACT EMAIL]`: an address people can write to
- `[COUNTRY]`: the governing law in the terms

Check with `grep -n '\[' privacy.html terms.html`.

## Publish on GitHub Pages

1. Create a **public** repo (e.g. `boiaura-site`) and push this folder to it.
2. Repo → Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The site appears at `https://<user>.github.io/<repo>/`.

The privacy policy URL goes into the Google OAuth consent screen (Branding → Privacy policy link)
and Google Play's store listing.

## Preview locally

    python3 -m http.server 8000    # then open http://localhost:8000

## Screenshots

`assets/shots/` comes from the app's screenshot test:
`SHOTS=1 flutter test test/screenshots/screens_test.dart`, then convert the PNGs in `build/shots/` to WebP.
