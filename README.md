# Defect Record Review site

## What's included
- `index.html`: the static review interface.
- `defects.json.gz`: the supplied 615-record dataset, gzip-compressed to make hosting and transfer easier.
- One record per view, Previous/Next navigation, and issue ID/title search.
- Release-note description, detailed issue, fixing PR details and inducing PR details.
- Sub-boxes for PR objects and related fields such as changed files, code diffs, review comments, labels and metrics.
- Editable LLM classification placeholder.
- Separate feedback fields for Authors A, B and C.
- Browser-local autosave and JSON feedback export.

## Preview locally
Because browsers commonly block `fetch()` when an HTML file is opened directly, run a small local server from this folder:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000

## Publish free with GitHub Pages
1. Create a GitHub repository (public repositories can use GitHub Pages for free).
2. Upload `index.html` and `defects.json.gz` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under the build/deployment settings, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site; the Pages screen shows its URL.

## Important feedback-storage limitation
This is a static site: it has no shared server/database. Classification notes and reviewer feedback autosave in the browser's local storage on that device/browser only. Each reviewer should export their feedback using **Export feedback** and send the resulting JSON file to the curator for consolidation. Feedback is not written back into `defects.json`.

## Data handling notes
The release-note description is read from `detailed_issue.defect_description`. The page accommodates records where fixing/inducing details are absent, and where the inducing PR object is a dictionary or a list. The LLM classification is not in the supplied dataset, so its panel starts blank and can be filled during review.

The page decompresses `defects.json.gz` in the browser using the standard `DecompressionStream` API (available in current major browsers).
