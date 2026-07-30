<div align="center">

# 📕 pdf-mit

### A Claude Code skill for everything PDF

*Read it, build it, merge it, fill it, watermark it, OCR it — all from a single skill, built entirely on public, permissively-licensed Python libraries.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-Claude%20Code-8A63D2)
![Status](https://img.shields.io/badge/status-active-success)

[What is it?](#-what-is-this) ·
[Installation](#-installation) ·
[How it activates](#-how-it-activates) ·
[Features](#-key-features) ·
[Structure](#-repository-structure) ·
[Author](#-author) ·
[License](#-license)

</div>

---

## 📖 What is this?

**pdf-mit** is a [Claude Code](https://claude.com/claude-code) skill that gives the agent a
complete, reliable workflow for working with PDF files — reading, creating, transforming, and
validating them — without relying on any paid API or proprietary service.

It wraps a handful of battle-tested Python libraries behind a consistent set of conventions
(UTF-8 everywhere, absolute `SKILL_DIR` resolution, text written via the file tool instead of
shell echoes) so that Claude Code can operate on PDFs predictably on Windows, whether it's
running under Claude Code or opencode. It also enforces a **mandatory proofread pass** whenever
the skill generates text of its own, so delivered documents don't ship with encoding artifacts,
doubled words, or stray spacing before punctuation.

If a task involves a `.pdf` file in any capacity — extracting its content, producing a new one,
combining several, splitting one apart, rotating pages, stamping a watermark, locking it with a
password, pulling out embedded images, filling in form fields, or reading a scanned document —
this is the skill that handles it.

## ✨ Key features

| Capability | Library used | Notes |
|---|---|---|
| **Extract text & tables** | `pdfplumber` | Per-page text extraction, with an optional table mode |
| **Create PDFs from scratch** | `reportlab` | Titles, paragraphs, tables, page breaks; XML markup for sub/superscripts |
| **Merge / split** | `pypdf` | Combine multiple files or split into one file per page |
| **Rotate pages** | `pypdf` | Arbitrary page rotation |
| **Watermark** | `pypdf` | Overlay a watermark page onto every page of a document |
| **Encrypt / decrypt** | `pypdf`, `pikepdf` | User/owner passwords, plus password-protected decryption |
| **Repair / optimize** | `pikepdf` | Linearize and clean up PDFs without needing `qpdf` installed |
| **Render to images** | `PyMuPDF` (fitz) | PDF → PNG at a configurable DPI, no Poppler dependency |
| **Fill forms** | `pypdf` | List and fill AcroForm fields via a JSON values file |
| **Overlay text on flat PDFs** | `reportlab` + `pypdf` | For scans/flat PDFs with no fillable fields |
| **OCR of scans** | `pytesseract` + `Pillow` | Optional — requires installing Tesseract separately |
| **Proofread before delivery** | built-in `spellcheck.py` | Flags encoding artifacts, doubled words, spacing issues |

All of the above libraries are permissively licensed (BSD, MIT, MPL), with the exception of
PyMuPDF (AGPL-3.0), which is isolated to the single rendering script — see [License](#-license)
for the swap-out note if that matters for your distribution.

## 🚀 Installation

### Global install (recommended)

```bash
# Windows
cd C:\Users\<your-user>\.claude\skills
git clone https://github.com/darce07/pdf-mit-claude-skill.git pdf-mit

# macOS / Linux
cd ~/.claude/skills
git clone https://github.com/darce07/pdf-mit-claude-skill.git pdf-mit
```

### Per-project install

```bash
cd /path/to/your/project
mkdir -p .claude/skills
cd .claude/skills
git clone https://github.com/darce07/pdf-mit-claude-skill.git pdf-mit
```

Restart Claude Code and the skill will appear automatically.

**Dependencies** (Python 3.13): `pypdf`, `reportlab`, `pdfplumber`, `PyMuPDF`, `pikepdf`,
`Pillow`. OCR is optional and needs `pytesseract` plus a local Tesseract install on PATH.

## 🎯 How it activates

The skill triggers automatically whenever a task touches a PDF file — the keywords below (from
`SKILL.md`'s frontmatter) are what Claude Code matches against:

> Use ALWAYS when doing anything with PDF files: reading or extracting text/tables, creating new
> PDFs, merging/splitting, rotating, watermarking, encrypting/decrypting, extracting or
> rendering images, filling forms, and OCR of scans.

Trigger phrases include `"PDF"`, `".pdf"`, `"merge PDF"`, and `"fill form"`. It deliberately does
**not** activate for Word, Excel, or PowerPoint files — those are handled by their own dedicated
skills.

## 🏗️ Repository structure

```
pdf-mit/
├── SKILL.md              # Full instructions Claude Code reads to operate the skill
├── README.md              # This file
├── LICENSE                 # MIT
├── .gitignore
└── scripts/
    ├── extract_text.py     # Text (and tables) per page, via pdfplumber
    ├── pdf_to_images.py     # PDF → PNG via PyMuPDF (no Poppler needed)
    ├── fill_form.py          # List / fill AcroForm form fields via pypdf
    └── spellcheck.py          # Proofreading pass: flags likely mistakes, prints full text
```

All scripts are run with `python -X utf8` to keep non-ASCII text intact on Windows.

## 👤 Author

**darce07**
- GitHub: [@darce07](https://github.com/darce07)

## 📄 License

MIT — see [LICENSE](LICENSE).

> **Note:** `pdf_to_images.py` depends on PyMuPDF (fitz), which is licensed AGPL-3.0 /
> commercial. If you need to redistribute this skill under different terms, swap that script's
> import for `pypdfium2` (Apache/BSD) or Poppler. Every other script and dependency in this
> project is permissively licensed (BSD/MIT/MPL).

---

<div align="center">

*Every page, every field, every form — handled without leaving the conversation.*

</div>
