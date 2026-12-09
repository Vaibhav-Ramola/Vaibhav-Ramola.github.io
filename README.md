# Personal research portfolio

A responsive static portfolio prototype. No framework, external assets, tracking, database, npm packages or build step. All styles and behavior are in `index.html`. `.nojekyll` tells GitHub Pages to serve the static file directly.

## Preview locally

Open `index.html` in a browser, or run the following from this directory:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000`. Stop with Ctrl+C.

## Before publishing

- Replace `Your Name` in the title, header, introduction and footer.
- Review the biography, research descriptions, project summaries and research status. Only publish material you are authorized to share; do not publish proprietary work, private repositories, unpublished results, datasets, or employer details without approval.
- Add confirmed profile links (GitHub, LinkedIn, Google Scholar, ORCID), public email, and your CV if desired. For CV, add `cv.pdf` in the site directory and replace the CV placeholder with `<a href="cv.pdf">Download CV (PDF)</a>`.
- Add repository links, verified findings, images or videos to the relevant project cards. The notebook currently lists planned articles; publish actual notes before linking to them.
- Review the site on desktop and mobile. Set the title and meta description to match your public identity.

## Deploy free with GitHub Pages

1. Create a public GitHub repository named `YOUR-USERNAME.github.io` (replace with your actual username). Do not create an initial README if using the commands below.
2. From the extracted directory, run:

```bash
git init -b main
git add index.html README.md .nojekyll
git commit -m "Create research portfolio"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
```

Alternatively upload all three files to the repository root using GitHub's web UI. You need to authenticate to GitHub to push. If you already have a user-site repository, review and integrate these files rather than overwriting it.

3. In repository Settings > Pages, choose **Deploy from a branch**, select **main** and **/(root)**, then Save.
4. After deployment succeeds, visit the URL shown in Settings > Pages, normally `https://YOUR-USERNAME.github.io/`.

Official docs: https://docs.github.com/en/pages/quickstart

## Updating

Edit the HTML and any assets, then commit and push your changes:

```bash
git add .
git commit -m "Update portfolio"
git push
```

The selected branch is published automatically. A custom domain can be added later from Settings > Pages (requires domain ownership and DNS configuration). Never place API keys or private files in a public repository.

## Next iteration

Split the single page into dedicated research/project/article pages as content grows. Add real project artifacts, figures, citations, and a MathJax or KaTeX integration if you publish mathematical notes. The current version intentionally has no fabricated links, papers, or metrics.
