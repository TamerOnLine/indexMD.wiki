# 🔁 Workflow Automation

indexMD provides automation scripts that streamline your documentation workflow, making it fast and repeatable.
This guide explains how each script works and how to integrate them into your routine.

---

## ⚙️ Main Automation Script: `build_all.py`

This is your all-in-one command for preparing, building, and verifying documentation.

### 🔧 What It Does:

1. Verifies if the virtual environment is active
2. Runs `setup_docs_structure.py` to ensure folder setup
3. Calls `prepare_docs.py` to convert `README.md` → `index.md`
4. Runs `mkdocs build`

### 🧪 Usage:

```bash
python build_all.py
```

If you’re not in a virtual environment, it will alert you with instructions to activate it first.

---

## 🧱 Supporting Script: `prepare_docs.py`

This script extracts content from your `README.md` and generates `docs/index.md` for MkDocs.
It also:

* Cleans unwanted sections like badges and ToC
* Fixes broken links
* Normalizes formatting

Run it independently when you want to preview or test changes:

```bash
python prepare_docs.py
```

---

## 🧰 Folder Setup Script: `setup_docs_structure.py`

Ensures your `docs/` folder contains required files and structure.
This includes:

* `sections/`, `stylesheets/`, `overrides/`, `screenshots/`
* Default markdown and CSS files

Run it manually if your folders are missing:

```bash
python setup_docs_structure.py
```

---

## 🤖 Future Automation Ideas

* GitHub Actions to auto-build on push
* Auto-commit updated `index.md`
* Deploy from `main` branch only if build succeeds

You can also chain scripts using a shell script or task runner like `make`, `invoke`, or `nox`.

---

## 📎 Pro Tip

All scripts are written in clean Python and fully editable — feel free to adapt them to fit your own documentation pipeline.

---

Automate once, document forever! 🔁
