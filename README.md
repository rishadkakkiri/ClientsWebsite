# Clients website

Static site for the Clients iOS app. No build step: plain HTML, CSS and a little JS.

| Page | File |
| --- | --- |
| Home | `index.html` |
| Privacy Policy | `privacy.html` |
| Terms of Use | `terms.html` |
| Support | `support.html` |
| Not found | `404.html` |

Shared styles and scripts are in `assets/`. Poppins is self-hosted in `assets/fonts/` (SIL OFL), so visitors' browsers don't contact Google Fonts.

## Preview locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy (GitHub Pages)

Push this folder to a repository, then go to Settings › Pages and deploy from the `main` branch, using the root folder.

## Before going live

- Check the support email (`support@replykitapp.com`) on every page.
- Check the governing law in `terms.html` §16 (currently UAE / Dubai).
- Update the "Last updated" date in privacy/terms whenever you change them.
- In Firebase Remote Config, point `aboutus` at the new site URL.
- In App Store Connect, set the Privacy Policy URL to `.../privacy.html` and the Support URL to `.../support.html`.
