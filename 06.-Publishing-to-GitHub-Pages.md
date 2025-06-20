# 📘 Publishing to GitHub Pages

Once your documentation is ready, you can publish it online using GitHub Pages.
This guide walks you through the steps to deploy your static site using MkDocs.

---

## 🌐 Step 1: Verify GitHub Repo Setup

* Your project must be a Git repository
* The remote URL should point to GitHub
* Example:

```bash
git remote -v
```

If you don’t see GitHub listed, add it:

```bash
git remote add origin https://github.com/YourUser/indexMD.git
```

---

## 🛠 Step 2: Enable GitHub Pages in `mkdocs.yml`

Make sure your config includes:

```yaml
site_name: indexMD
repo_url: https://github.com/YourUser/indexMD
site_url: https://YourUser.github.io/indexMD
```

Optional (for logo or metadata):

```yaml
repo_name: indexMD
edit_uri: edit/main/docs/
```

---

## 🚀 Step 3: Deploy with MkDocs

Run the following command to build and publish:

```bash
mkdocs gh-deploy
```

This will:

* Build the site into the `site/` directory
* Push to the `gh-pages` branch
* Trigger GitHub Pages to publish the site

> 💡 You must commit all changes before deploying.

---

## 🔍 Step 4: Visit Your Live Site

After deployment, go to:

```text
https://YourUser.github.io/indexMD
```

The site is now live and updates every time you run `mkdocs gh-deploy`.

---

## 🧹 Troubleshooting

* If you get a 404, check if the repo is public and the `gh-pages` branch exists
* If using a custom domain, make sure `CNAME` is set up
* Re-run `mkdocs gh-deploy` after fixing config issues

---

Ready to share your docs with the world? 🌍
