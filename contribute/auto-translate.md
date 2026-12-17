# Automatic translation investigation

## Japanese translations (2026-12-17)

The project-level `weblate.autotranslate.autotranslate` add-on (ID `17881`) is configured with:

- Source: machine translation (`auto_source=mt`)
- Engine: LibreTranslate
- Query: `state:empty`
- Mode: `approved`
- Scope: the whole project (`component=null`)
- Threshold: `80` (lowered from `90` to `85`, then to `80`)

After the first threshold change, Weblate recorded one automatic-translation event at 03:58, about two minutes after the setting changed to `85`. The audit confirms that the threshold was the only setting changed. However, that translation event has `change_origin.scope=ui`, so the logs do not prove that the threshold change caused it. The exact API count of empty Japanese strings was `692`; the UI had been reported as `693`, but an exact API baseline of `693` was not captured.

After lowering the threshold to `80`, the exact empty-string count remained `692`, with no newer automatic-translation events in the checked history. The add-on's manual trigger endpoint rejected the request because the add-on cannot be triggered manually. Direct translation requests were also rejected because a translation run was already in progress; those requests reported no strings updated and returned no task URL. Therefore, a further decrease after setting the threshold to `80` was not verified.

## Relevant Weblate API endpoints

- `GET /api/addons/17881/` reads the add-on configuration.
- `PATCH /api/addons/17881/` changes its configuration. The `configuration` object must retain the other settings when changing `threshold`.
- `GET /api/translations/axonivy/doc/ja/units/?q=state%3Aempty&page_size=1` returns the exact empty-string count in `count`.
- `GET /api/translations/axonivy/doc/ja/changes/?action=6` lists automatic-translation events (`action=6`).
- `GET /api/projects/axonivy/changes/?action=61` lists add-on configuration changes (`action=61`).
- `POST /api/addons/17881/trigger/` attempts to manually run the add-on; Weblate returned HTTP 400 because manual triggering is unsupported for this add-on.
- `POST /api/translations/axonivy/doc/ja/autotranslate/` requests a translation pass directly. The attempted request used `mode=approved`, `q=state:empty`, `auto_source=mt`, `engines=["libretranslate"]`, and the current threshold; Weblate reported that a run was already in progress and updated no strings.