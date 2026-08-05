# AI Operating Engine — Investor Demo

A self-contained HTML presentation deck, published as a static site via GitHub Pages.

**Live:** https://ihab7655.github.io/ai-engine-deck/

## Notes

- `index.html` is fully self-contained — fonts, images, and styles are all inlined
  as `data:` URIs. There are no external assets and no build step.
- `robots.txt` and a `noindex` meta tag keep the deck out of search results.
  The link still works for anyone you share it with.
- `.nojekyll` disables Jekyll processing so GitHub Pages serves the file as-is.

## Updating the deck

Replace `index.html`, keep the `<meta name="robots" ...>` tag in the `<head>`,
then commit and push to `main`. GitHub Pages redeploys automatically.
