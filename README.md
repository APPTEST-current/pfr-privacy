# PFR_cr Privacy Policy — GitHub Pages

This folder contains the public privacy policy page for the **PFR_cr** iPad app.

## Files

- `index.html` — privacy policy page (the GitHub Pages entry point)
- `.nojekyll` — keeps GitHub Pages from running Jekyll on this static folder

## Publish on GitHub Pages

1. Create a **public** GitHub repository (suggested name: `pfr-privacy`).
2. Upload the contents of this folder to the repository root on the `main` branch.
3. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, select `main` and `/(root)`, then save.
4. Wait a few minutes; the public URL will be:

   `https://<github-username>.github.io/pfr-privacy/`

5. Verify the URL opens without logging in, then add it to:
   - App Store Connect → TestFlight → Test Information → Privacy Policy URL
   - App Store Connect → App Information → Privacy Policy URL
   - `docs/TESTFLIGHT_RELEASE.md`

## Content facts

- App name: `PFR_cr`
- Developers: Ruby Chen & Wenchao Zhao
- Contact: `APPTEST@currentlighting.com`
- Effective date: December 21, 2026

No account credentials, tokens, or secrets belong in this folder.
