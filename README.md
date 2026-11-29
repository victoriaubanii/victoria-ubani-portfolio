# Victoria Ubani

A one page portfolio for Victoria Ubani, a reflective writer and researcher in Lagos. It is built as a two ink parish bulletin: newsprint ground, black ink, one liturgical violet, a Bodoni nameplate, a halftone portrait and departments of work, writing, notices and correspondence.

The page is career first. A hiring manager should be able to learn who she is, that she publishes steadily, what she has done commercially, and how to reach her, without scrolling twice.

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | All content and links, no build step |
| `styles.css` | Tokens, the print grid, responsive rules |
| `script.js` | Current year only |
| `assets/Victoria-Ubani-Marketing-CV.pdf` | Downloadable CV |
| `assets/victoria-portrait.jpg` | The photograph she sent, printed as a colour halftone |
| `PRODUCT.md` | Durable product truth for future edits |

## Content sources

- Substack: https://victoriaubani.substack.com (seven dispatches, July to November 2026)
- Medium: https://medium.com/@ubaniivictoria (seven essays, four in Illumination)
- CV: `assets/Victoria-Ubani-Marketing-CV.pdf`

Titles, subtitles, publications and dates are as published. Update the index by hand when a new piece goes out, and move the "This week's dispatch" strip to the newest one.

## Preview

```sh
python3 -m http.server 4173
```

Then open http://localhost:4173.

## Deploy

Static, no build. Deployed on Vercel at https://victoria-ubani.vercel.app/:

```sh
npx vercel --prod
```

## Notes

- Type: Bodoni Moda (nameplate, headings) and Spectral (body), loaded from Google Fonts.
- All colour comes from three tokens in `:root`: `--paper`, `--ink`, `--spot`.
- The halftone is a CSS dot screen over the real photograph, not an edited image.
- Reduced motion and print styles are handled.
