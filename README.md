# mniedermaier.github.io

Redirect user site.
After the OTsecNotes repository moved to `industrialcyberschool/notes`, its old Pages URL
`mniedermaier.github.io/OTsecNotes/` returns 404. A user site at the root of
`mniedermaier.github.io` serves the old path again:

- `OTsecNotes/index.html`: meta refresh and canonical to https://industrialcyberschool.com/notes/
- `404.html`: any other `/OTsecNotes/<rest>?<query>` (PDFs, `viewer.html?file=…`, thumbnails)
  goes to `https://industrialcyberschool.com/notes/<rest>?<query>`; the old ZIP name
  `OTsecNotes-all-documents.zip` maps to `ot-security-notes-all.zip`. Other paths show a plain 404.

Caveat: if the user site ever gets a custom domain, the `mniedermaier.github.io` URLs follow it.

Matching is case-sensitive, as GitHub Pages paths are: only `/OTsecNotes/...` (exact case)
is redirected; `/otsecnotes/...` gets the plain 404. GitHub Pages also serves
`OTsecNotes/index.html` for `/OTsecNotes` and `/OTsecNotes/`, so those never reach `404.html`.
