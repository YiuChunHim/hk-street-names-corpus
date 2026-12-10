# Hong Kong Street Names — Static Corpus Explorer

## Files
- `index.html` — website interface, search, filters, visualizations, codebook and report-writing page.
- `data.json` — the 500 core corpus records used by the website.

## Run locally
Browsers may block `fetch()` from a `file://` URL. Run a static server in this folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html`, `data.json`, and this README to the repository root.
3. In **Settings → Pages**, choose deployment from the `main` branch and `/ (root)`.
4. Save and open the published Pages URL.

No server-side code or database is used.

## Features
- Keyword search across English and Traditional Chinese names.
- Category and human-check filters.
- Interactive bilingual term network with controls for number of English terms and minimum link frequency.
- Clickable bilingual keyword cloud.
- Clickable category × human-check heat map.
- Sortable table and filtered CSV export.
- URL query parameters preserve search and filter state.
- Codebook page and report-writing page.
- Report drafts are saved in the visitor's browser local storage and can be exported as Markdown.

## Data handling note
The uploaded CSV has 500 rows. The site uses the five core fields: `source_text`, `target_text`, source URL, `category`, and `human_checked`. The uploaded spreadsheet also contains additional sparsely populated columns (including correction notes and extra street-name entries); these are not included in the website's corpus view or visualizations. If those columns are intended to be part of the research corpus, they should be reviewed and incorporated before publication.

Before publishing the corpus publicly, confirm that the source dataset's reuse terms permit redistribution and public display. The website does not itself grant any rights to the underlying source data.
