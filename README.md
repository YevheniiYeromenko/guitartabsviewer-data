# guitartabsviewer-data

Static file store for [guitartabsviewer.web.app](https://guitartabsviewer.web.app).

Contains Guitar Pro tab files (`.gp3` / `.gp4` / `.gp5` / `.gtp`) laid out as:

```
tabs/<first2>/<id>.<ext>
```

where `<id>` is a 12-char SHA1 derived from `(slug_artist, slug_song)` in
the source catalog.

Files are served via the **jsDelivr** CDN (free, global, unmetered):

```
https://cdn.jsdelivr.net/gh/YevheniiYeromenko/guitartabsviewer-data/tabs/<first2>/<id>.<ext>
```

The site itself lives in a separate repo. Do not edit files here by hand —
regenerate with `web/data-pipeline/github_populate.py` from the source
archive.
