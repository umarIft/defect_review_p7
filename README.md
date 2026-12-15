# Defect Record Review site (new format)

This package is configured for the new record format only. It currently includes the single example record supplied for layout testing. Replace `defects.json.gz` with a gzip-compressed JSON array containing the full new-format dataset before publishing the complete review collection. The page also accepts one new-format record as a root JSON object after decompression.

## Preview locally

Run `python -m http.server 8000` in this folder and open http://localhost:8000.

## Publish with GitHub Pages

1. Create a GitHub repository and upload `index.html`, `defects.json.gz`, and this README to its root.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**, choose `main` and `/(root)`, then save.

## Review workflow

- Use Previous/Next or search by issue ID/title.
- PR evidence is expandable; review comments are shown individually and SonarQube findings are nested.
- Classification and Author A/B/C feedback autosave in the current browser only.
- Use **Export feedback** to download a JSON file for consolidation. Reviewers on separate devices do not share feedback automatically.

The LLM classification summary is intentionally a manual field because it is not present in the supplied example record.


Code diffs are displayed with stronger visual highlighting: added lines use a green background and left border, removed lines use a reddish background and left border, and unchanged context remains neutral.


## Diff truncation metadata

Each `code_diff` entry can include a `truncation` object:

- `truncated`: whether the diff content was shortened.
- `character_limit`: configured maximum character count.
- `original_character_count`: character count before truncation.
- `included_character_count`: character count retained.
- `omitted_character_count`: character count omitted.

The review page displays a **TRUNCATED** or **COMPLETE** indicator and the available counts for each diff. It also renders added lines in green, removed lines in red, hunk headers in muted blue, and file metadata in grey. If the truncation object is absent, the page displays “No truncation metadata” rather than assuming the diff is complete.

The page also accepts a legacy boolean `truncated` field if present.
