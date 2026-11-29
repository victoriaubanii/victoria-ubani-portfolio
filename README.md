# Victoria Ubani

A single black page that points to Victoria Ubani's reflective writing. Set like a printed bulletin: a nameplate, a lead, an index of pieces, a colophon. No images, no marketing, no contact details.

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | All content and links, no build step |
| `styles.css` | Tokens, grid, responsive rules |
| `script.js` | Current year only |
| `PRODUCT.md` | Product truth and content rules |
| `DESIGN.md` | The design system |

## Content rules

- Reflective writing only. Marketing, SEO and career pieces are excluded by her request.
- No email, LinkedIn, CV, location, availability or photograph.
- Every title links to the piece where it was published.

## Sources

- Substack: https://victoriaubani.substack.com
- Medium: https://medium.com/@ubaniivictoria

Add a new piece by copying an entry in `#readings` and updating the date, title, subtitle, source and URL. Update the count in the lead if the total changes.

## Preview

```sh
python3 -m http.server 4173
```

Then open http://localhost:4173.

## Deploy

Static, no build. Vercel deploys on push to main:

```sh
git push origin main
```

Live at https://victoria-ubani.vercel.app/.

## Notes

- Type: Bodoni Moda and Spectral from Google Fonts.
- Three colour tokens in `:root`: `--paper`, `--ink`, `--spot`.
- Reduced motion and print styles handled.
