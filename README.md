# Sprocket

Sprocket Financial Services, Inc. — Move Money Fast.

## Repository layout

- [`site/`](site/): the marketing website for [sprocket.financial](https://sprocket.financial). A static, responsive single page (`index.html`, `styles.css`), a placeholder privacy page, logo assets and the `CNAME` file for the custom domain. It loads its colors and fonts from `style-guide/tokens.css`. The page defaults to the dark theme, follows the visitor's system setting where the browser reports one, and has a light/dark toggle in the header.
  - [`site/assets/email/`](site/assets/email/): transparent PNGs for email (the coral symbol at 2x and 3x, and the color and reversed logos at 2x). They're published with the site, so they load in email from `https://sprocket.financial/assets/email/`.
- [`email-signature/`](email-signature/): the standard Sprocket email signature. The HTML template (`sprocket-email-signature.html`), a light/dark preview and setup steps for Gmail, Outlook and Apple Mail. The template's image points to `site/assets/email/sprocket-symbol-coral@2x.png` on the live site.
- [`style-guide/`](style-guide/): the Sprocket brand and design system. The brand book (`README.md`), design tokens as CSS variables (`tokens.css`) and JSON (`tokens.json`), and logo files (`logos/`).
- [`.github/workflows/pages.yml`](.github/workflows/pages.yml): deploys the site to GitHub Pages on every push to `main` that changes `site/` or `style-guide/`. It copies `style-guide/tokens.css` into the published site, so brand changes carry through automatically.

## How files map to website addresses

Everything in `site/` is published at the root of the website, so a file's address is its path with `site/` removed:

| File in this repository | Address on the website |
|---|---|
| `site/index.html` | `https://sprocket.financial/` |
| `site/assets/email/sprocket-symbol-coral@2x.png` | `https://sprocket.financial/assets/email/sprocket-symbol-coral@2x.png` |
| `style-guide/tokens.css` (copied in by the deploy workflow) | `https://sprocket.financial/style-guide/tokens.css` |

Files outside `site/` and `style-guide/tokens.css`, such as `email-signature/`, aren't published; download them from GitHub.

## Previewing the site locally

From the repository root:

```sh
ln -s ../style-guide site/style-guide   # one time; this link is git-ignored
cd site && python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deployment

GitHub Pages is enabled with **Settings → Pages → Source: GitHub Actions**, and the site is served at the custom domain `https://sprocket.financial/` (set in the same settings page, with the `CNAME` file in `site/`). Every push to `main` that changes `site/` or `style-guide/` redeploys it within a minute or two.
