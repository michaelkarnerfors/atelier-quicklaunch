# Atelier Books v1.0

The first stable release of Atelier Books — a self-contained writing studio for independent authors.

Download the ZIP. Open in VS Code. Write your book.

---

## What is Atelier Books?

Atelier Books is the standalone, zero-configuration entry point to [Atelier](https://github.com/michaelkarnerfors/atelier) — a free, open-source writing studio built on Pandoc, XeLaTeX, and Vale.

Everything you need to write and publish a professional-quality book is pre-installed inside a Docker container. There is nothing to configure and no writing tools to install on your computer.

---

## What's included

- **One-command builds** — type `atelier all` to produce PDF, EPUB, and Word document simultaneously
- **Print-ready PDF** via XeLaTeX — professional typesetting out of the box
- **Valid EPUB3** for ebook platforms
- **MS Word output** for collaborators and editors
- **Standard Manuscript Format** (`atelier smf`) — double-spaced, Times New Roman, running header, ready for agent submissions
- **Vale prose linting** (`atelier lint`) with pre-packaged style rules for passive voice, weasel words, filter words, and more
- **Project structure** ready to go: `manuscript/`, `graphics/`, `templates/`, `bible/`, `scratchpad/`
- **VS Code integration** with build tasks and a curated set of writing extensions

---

## Getting started

See the [README](README.md) for prerequisites and setup instructions — it takes about ten minutes from a standing start.

For full documentation once you are inside the studio, type `atelier help` in the terminal.

---

## Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop) (Windows) or [OrbStack](https://orbstack.dev) / Docker Desktop (macOS)
- [Visual Studio Code](https://code.visualstudio.com) with the **Container Tools** extension by Microsoft

---

## Part of the Atelier family

Atelier Books is the fast-track entry point. The full [Atelier repository](https://github.com/michaelkarnerfors/atelier) includes the Lean Track setup (no Docker required), template authoring documentation, and the complete toolchain source.
