# MkDocs + Material + GitHub Pages — Deployment Guide

## 1. Goal

Publish Markdown-based stock research as a professional website using:

```text
Markdown
   ↓
MkDocs
   ↓
Material for MkDocs
   ↓
GitHub
   ↓
GitHub Actions
   ↓
GitHub Pages
```

The final site uses the default GitHub Pages URL:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/
```

For this project:

```text
https://ajeetyadab.github.io/stockresearch_and_analysis/
```

---

# 2. Project Structure

A suitable project structure is:

```text
stock_research/
│
├── docs/
│   ├── index.md
│   │
│   ├── companies/
│   │   └── Ashok_leyland.md
│   │
│   ├── concepts/
│   ├── frameworks/
│   └── sectors/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── .gitignore
└── mkdocs.yml
```

---

# 3. Install MkDocs Material

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install Material for MkDocs:

```bash
pip install mkdocs-material
```

Check installation:

```bash
mkdocs --version
```

---

# 4. Basic `mkdocs.yml`

A minimal configuration is:

```yaml
site_name: Research and Analysis of stocks

theme:
  name: material
```

To add multiple Markdown pages:

```yaml
site_name: Research and Analysis of stocks

theme:
  name: material

nav:
  - Home: index.md

  - Companies:
      - Ashok Leyland: companies/Ashok_leyland.md
```

## Important YAML rules

Spacing matters.

Correct:

```yaml
- Home: index.md
```

Correct:

```yaml
- Ashok Leyland: companies/Ashok_leyland.md
```

Incorrect:

```yaml
- Home:index.md
```

Incorrect:

```yaml
-Ashok Leyland:companies/Ashok_leyland.md
```

---

# 5. Test Locally

Run:

```bash
mkdocs serve
```

MkDocs starts a development server, normally at:

```text
http://127.0.0.1:8000/
```

Now Markdown changes can be viewed immediately in the browser.

---

# 6. Syntax Highlighting

For Material for MkDocs, configure Markdown extensions:

```yaml
markdown_extensions:
  - pymdownx.highlight
  - pymdownx.superfences
```

Then specify the language in Markdown code blocks:

````markdown
```python
from flask import Flask

app = Flask(__name__)
```
````

The `python` after the opening triple backticks tells MkDocs which syntax highlighting rules to use.

---

# 7. GitHub Repository

Create a GitHub repository.

Example:

```text
stockresearch_and_analysis
```

For a public research website, a public repository is appropriate.

Do not upload the virtual environment.

Use `.gitignore`:

```text
.venv/
venv/
__pycache__/
site/
```

---

# 8. Push the Local Project to GitHub

Inside the project directory:

```bash
git init
```

Check files:

```bash
git status
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial stock research"
```

Connect the local repository to GitHub:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

Set the main branch:

```bash
git branch -M main
```

Push:

```bash
git push -u origin main
```

---

# 9. First Deployment Problem We Faced

We initially created a GitHub Actions workflow using:

```yaml
- name: Setup Pages
  uses: actions/configure-pages@v5
```

The MkDocs build worked:

```text
Checkout                 ✓
Setup Python             ✓
Install MkDocs Material  ✓
Build documentation      ✓
```

But deployment failed at:

```text
Setup Pages               ✗
```

The important error was:

```text
Get Pages site failed.
Please verify that the repository has Pages enabled
and configured to build using GitHub Actions.

Error: Not Found
```

### What this meant

The Markdown and MkDocs configuration were **not the problem**.

MkDocs successfully generated the website.

The problem was the GitHub Pages configuration/API setup.

---

# 10. GitHub Pages Configuration

Go to:

```text
Repository
→ Settings
→ Pages
```

Under:

```text
Build and deployment
```

set:

```text
Source: GitHub Actions
```

Do not enter a custom domain unless you actually own one.

For the default GitHub Pages URL, leave:

```text
Custom domain: empty
```

The site will use:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/
```

---

# 11. Final GitHub Actions Workflow

The working workflow is:

```yaml
name: Deploy MkDocs

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:

  build:
    runs-on: ubuntu-latest

    steps:

      - name: Checkout
        uses: actions/checkout@v6

      - name: Setup Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.x"

      - name: Install MkDocs Material
        run: pip install mkdocs-material

      - name: Build documentation
        run: mkdocs build

      - name: Setup Pages
        uses: actions/configure-pages@v5
        with:
          enablement: true

      - name: Upload site
        uses: actions/upload-pages-artifact@v4
        with:
          path: site

  deploy:
    needs: build

    runs-on: ubuntu-latest

    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    steps:

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

---

# 12. Why the Final Workflow Works

The workflow has two jobs.

## Build

```text
build
 ↓
Checkout repository
 ↓
Install Python
 ↓
Install MkDocs Material
 ↓
mkdocs build
 ↓
site/
 ↓
Upload Pages artifact
```

`mkdocs build` converts the Markdown documentation into a static website inside:

```text
site/
```

The `site/` directory is then uploaded as a GitHub Pages artifact.

## Deploy

The second job:

```yaml
deploy:
  needs: build
```

waits for the build job to succeed.

Then:

```text
GitHub Pages artifact
        ↓
actions/deploy-pages
        ↓
GitHub Pages
```

---

# 13. Important Fixes We Made

## Fix 1 — Incorrect Markdown path

The file was located at:

```text
docs/companies/Ashok_leyland.md
```

But the navigation initially referenced:

```yaml
- Ashok Leyland: Ashok_leyland.md
```

That caused a 404.

Correct:

```yaml
- Ashok Leyland: companies/Ashok_leyland.md
```

### Rule

The path in `nav` is relative to the `docs/` directory.

```text
docs/
└── companies/
    └── Ashok_leyland.md
```

therefore:

```yaml
companies/Ashok_leyland.md
```

---

# 14. Fix 2 — YAML Spacing

YAML is indentation-sensitive.

Incorrect:

```yaml
- Home:index.md
```

Correct:

```yaml
- Home: index.md
```

Incorrect:

```yaml
-Ashok Leyland:companies/Ashok_leyland.md
```

Correct:

```yaml
- Ashok Leyland: companies/Ashok_leyland.md
```

When MkDocs produces strange URLs or says a page cannot be found, check YAML indentation and spacing first.

---

# 15. Fix 3 — GitHub Pages Source

The GitHub repository's Pages setting must use:

```text
Source → GitHub Actions
```

This is required for the custom GitHub Actions deployment workflow.

---

# 16. Fix 4 — `configure-pages`

The initial workflow failed at:

```yaml
uses: actions/configure-pages@v5
```

because GitHub returned:

```text
Error: Not Found
```

The final workflow explicitly includes:

```yaml
with:
  enablement: true
```

This allows the Pages configuration action to enable Pages when necessary.

---

# 17. Fix 5 — Deployment Environment

The final deployment job includes:

```yaml
environment:
  name: github-pages
  url: ${{ steps.deployment.outputs.page_url }}
```

The deployment action is:

```yaml
uses: actions/deploy-pages@v4
```

This separates building the site from deploying it.

---

# 18. Full Deployment Flow

After everything is configured, the normal workflow is very simple.

Edit a Markdown file:

```text
docs/companies/Ashok_leyland.md
```

Then:

```bash
git add .
```

```bash
git commit -m "Update Ashok Leyland research"
```

```bash
git push
```

GitHub automatically starts the workflow:

```text
git push
    ↓
GitHub Actions
    ↓
Checkout
    ↓
Setup Python
    ↓
Install MkDocs Material
    ↓
mkdocs build
    ↓
Upload Pages artifact
    ↓
Deploy to GitHub Pages
    ↓
Website updated
```

No manual server is required.

---

# 19. Local vs Production

## Local development

Use:

```bash
mkdocs serve
```

This gives you:

```text
http://127.0.0.1:8000/
```

Use this while writing and testing research.

## Production

Use:

```bash
git push
```

GitHub Actions handles:

```text
mkdocs build
+
GitHub Pages deployment
```

---

# 20. Final Mental Model

Remember only this:

```text
                 WRITE
                   │
                   ▼
              Markdown
                   │
                   ▼
                MkDocs
                   │
                   ▼
              Material
                   │
                   ▼
              git push
                   │
                   ▼
           GitHub Actions
                   │
          ┌────────┴────────┐
          ▼                 ▼
     mkdocs build      Pages deploy
          │                 │
          └────────┬────────┘
                   ▼
             GitHub Pages
                   │
                   ▼
                WEBSITE
```

For the stock research project, the Markdown files are the source of truth. GitHub Actions simply turns those files into the public website whenever changes are pushed.
