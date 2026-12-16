# Aouwal Static Site Export — documentation

Documentation website for the **Aouwal Static Site Export – Static Site Generator** WordPress plugin, built with MkDocs and hosted on Read the Docs.

Published at: https://aouwal-aouwal-static-site-export.readthedocs-hosted.com/

## Structure

```
.readthedocs.yaml    # Read the Docs build config (MkDocs + requirements)
mkdocs.yml           # site config (readthedocs theme) and navigation
requirements.txt     # mkdocs<2
docs/
  index.md           # home: overview, requirements, install, first export
  screens/           # one page per plugin screen
    overview.md
    export.md
    compare.md
    log.md
    history.md
    settings.md
    deploy.md
    diagnostics.md
    help.md
  images/            # screenshots used by the screen pages
```

## Build locally

```bash
pip install -r requirements.txt
mkdocs serve
```

## Adding a page

1. Create `docs/screens/<name>.md` (or any path under `docs/`).
2. Add it to `nav` in `mkdocs.yml`.
3. For images, put the PNG in `docs/images/` and reference it relatively:

   ```markdown
   ![The Export tab](images/export.png)
   ```

   Screenshots are cropped to the plugin UI (no WordPress admin chrome). Capture replacements at about 1440 px wide and overwrite the PNG with the same name.
