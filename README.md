# Amazon Candidate Report

This folder is a clean static GitHub Pages payload.

Files:

- `index.html` - reusable browser report template
- `data/report-data.json` - exported workbook data
- `assets/images/` - optional cached Amazon product images
- `.nojekyll` - disables Jekyll processing on GitHub Pages

1688 matching is currently disabled. The page only renders Amazon candidate rows and the original price-structure fields from the workbook.

Refresh workflow:

```bash
cd "/Users/xiaoyu/Documents/New project"
/Users/xiaoyu/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/bin/python3 scripts/export-amazon-report-data.py
cd "/Users/xiaoyu/Documents/New project/publish/amazon-1688-margin-report"
git add index.html data/report-data.json README.md
git commit -m "Refresh report data"
git push
```

Recommended GitHub Pages setup:

1. Create a new public GitHub repository, for example `amazon-1688-margin-report`.
2. Upload only the files in this folder.
3. In the repository, open `Settings -> Pages`.
4. Set `Build and deployment` to `Deploy from a branch`.
5. Choose branch `main` and folder `/ (root)`.
6. Save.

The site URL will usually be:

```text
https://<your-github-username>.github.io/amazon-1688-margin-report/
```

Do not upload the parent project folder. It contains local scripts, caches, and private configuration that are not needed for the report.
