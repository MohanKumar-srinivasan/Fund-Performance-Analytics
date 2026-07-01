# Dashboard Development (Power BI / Tableau) — Deliverables

This package contains everything for the **Dashboard Development** task card (Due: 30 Jun 2026).

## What's inside
- **bluestock_mf_dashboard.html** — the working interactive dashboard (open directly in any browser).
  Has all 4 pages, slicers, sortable scorecard, drill-through, tooltips.
- **Dashboard.pdf** — exported 4-page PDF version.
- **page_screenshots/** — the 4 individual PNG exports (one per page), as required by the task.
- **PowerBI_Build_Guide.md** — step-by-step instructions to rebuild this natively in Power BI Desktop
  and produce the actual `bluestock_mf_dashboard.pbix` file (a `.pbix` can only be created by Power BI
  Desktop itself, not generated externally).
- **data/** — the 10 cleaned CSV source tables.
- **database/bluestock_mf.db** — SQLite database (connect via ODBC or import CSVs directly, per the guide).

## Still owed for full task completion
The task's deliverables list `bluestock_mf_dashboard.pbix` specifically. To produce that file:
1. Open Power BI Desktop.
2. Follow `PowerBI_Build_Guide.md` (connects to the SQLite DB or CSVs, builds relationships, all 4 pages,
   slicers, drill-through).
3. File → Save As → `bluestock_mf_dashboard.pbix`.
4. File → Export → Export to PDF (to refresh `Dashboard.pdf` with native Power BI styling, if desired).

---

# How to upload this to GitHub

## Option A — Using the GitHub website (no installs, easiest)
1. Go to https://github.com and log in (or sign up if you don't have an account).
2. Click the **+** icon (top right) → **New repository**.
3. Name it (e.g. `bluestock-mf-dashboard`), choose Public or Private, then click **Create repository**.
4. On the new repo page, click **uploading an existing file** (link in the "Quick setup" section).
5. Drag and drop this whole folder's contents (or the zip, then extract first — GitHub's web uploader
   does not accept zip files directly, you must drop the individual files/folders).
6. Scroll down, add a commit message like "Add Power BI dashboard deliverables", click **Commit changes**.

## Option B — Using Git on your computer (recommended if you'll keep updating it)
Open a terminal and run:

```bash
# 1. Create a folder and copy all the deliverable files into it
mkdir bluestock-mf-dashboard
cd bluestock-mf-dashboard
# (copy/extract all files from this package into this folder)

# 2. Initialize git and connect to GitHub
git init
git add .
git commit -m "Add Power BI dashboard deliverables"

# 3. Create the repo on GitHub first (via website, Option A steps 1-3), then:
git remote add origin https://github.com/YOUR-USERNAME/bluestock-mf-dashboard.git
git branch -M main
git push -u origin main
```

You'll be prompted for GitHub credentials — if you have 2FA enabled, you'll need a
[Personal Access Token](https://github.com/settings/tokens) instead of your password (GitHub no longer
accepts plain passwords for git operations over HTTPS).

## Note on the .db and large files
GitHub has a 100MB per-file limit on the free tier. The `bluestock_mf.db` SQLite file in this package
should be well under that, but if you add the full NAV history CSV or a larger `.pbix` later and it's
close to 100MB, consider using [Git LFS](https://git-lfs.github.com/) (Large File Storage) instead of
a plain commit.

## Quick sanity check after upload
Open the repo on GitHub and confirm `bluestock_mf_dashboard.html` and the PNGs show up — GitHub will
render the PNGs inline but **not** the interactive HTML dashboard (GitHub doesn't execute JS in repo
file previews). To actually view the live HTML dashboard online, either:
- Download it and open locally, or
- Enable **GitHub Pages** (repo → Settings → Pages → Deploy from branch → main → / (root)) — this gives
  you a live URL like `https://YOUR-USERNAME.github.io/bluestock-mf-dashboard/bluestock_mf_dashboard.html`.
