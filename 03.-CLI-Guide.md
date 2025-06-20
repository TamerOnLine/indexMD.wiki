# 🧠 indexMD CLI Guide

The command-line interface (CLI) of **indexMD** is your main control panel for automating documentation tasks.
This guide explains each menu option and what it does.

---

## 📥 How to Launch the CLI

Once your environment is set up, launch the CLI with:

```bash
py cli.py
```

You will see a numbered menu like this:

```text
🔐 indexMD Control Panel
==========================
1. 📦 Build documentation
2. 🧽 Prepare docs only
3. 🌐 Serve locally
4. 🚀 Deploy to GitHub Pages
5. 🔍 Show version
0. ❌ Exit
==========================
```

---

## 📋 Menu Options Explained

### `1. Build documentation`

Runs the full automation flow:

* Prepares README → `index.md`
* Builds the MkDocs static site

```bash
python build_all.py
```

---

### `2. Prepare docs only`

Extracts content from `README.md` and converts it to `docs/index.md`.
Useful if you want to preview changes before building.

```bash
python prepare_docs.py
```

---

### `3. Serve locally`

Starts a local development server at `http://127.0.0.1:8000/` so you can preview your site in the browser.

```bash
mkdocs serve
```

---

### `4. Deploy to GitHub Pages`

Builds and pushes the documentation site to GitHub Pages.
Make sure the `mkdocs.yml` file is configured correctly.

```bash
mkdocs gh-deploy
```

---

### `5. Show version`

Displays the current version of key tools (CLI version, MkDocs, etc.).

```bash
📦 indexMD CLI v1.0.0
```

---

### `0. Exit`

Safely exits the CLI menu.

---

## 💡 Pro Tip

You can automate repeated tasks by calling the scripts directly:

* `prepare_docs.py` for just converting content
* `build_all.py` to run the full flow

---

For any issues or enhancements, [[open a discussion](https://github.com/TamerOnLine/indexMD/discussions)](https://github.com/TamerOnLine/indexMD/discussions) or visit the [[Wiki Home](https://chatgpt.com/c/Home)](./Home).

Happy documenting! 🧠