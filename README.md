# Tarbiat Modares University LaTeX Thesis Template

[![LaTeX build](https://github.com/shokoofe-akbari/TMU-Thesis-Template/actions/workflows/latex.yml/badge.svg)](https://github.com/shokoofe-akbari/TMU-Thesis-Template/actions/workflows/latex.yml)
[![Latest release](https://img.shields.io/github/v/release/shokoofe-akbari/TMU-Thesis-Template?label=release)](https://github.com/shokoofe-akbari/TMU-Thesis-Template/releases/latest)

[راهنمای فارسی](README.fa.md)

**Start writing your mathematics thesis in Persian, without building the LaTeX structure from scratch.** This student-maintained template provides independent MSc and PhD projects for the Faculty of Mathematical Sciences at Tarbiat Modares University. It includes Persian and English front matter, sample chapters, mathematical notation, figures and tables, and two bibliography workflows.

> [!IMPORTANT]
> This is a technical, student-maintained edition, not an official university release. Before submission, verify the current requirements with your faculty and university.

## Choose a template

| Degree | Standalone ZIP | Main document | Example PDF |
| --- | --- | --- | --- |
| MSc | [Download MSc](https://github.com/shokoofe-akbari/TMU-Thesis-Template/releases/latest/download/TMU-Thesis-MSc.zip) | `Mas_Thesis_TMU.tex` | [Preview](MSc/Mas_Thesis_TMU.pdf) |
| PhD | [Download PhD](https://github.com/shokoofe-akbari/TMU-Thesis-Template/releases/latest/download/TMU-Thesis-PhD.zip) | `PhD_Thesis_TMU.tex` | [Preview](PhD/PhD_Thesis_TMU.pdf) |

Each ZIP contains a self-contained template with its own fonts, class, sample chapters, images and build tools. Use the [Releases page](https://github.com/shokoofe-akbari/TMU-Thesis-Template/releases) for versioned downloads and `SHA256SUMS.txt`.

## Build your first PDF

Install a complete TeX Live 2024 (or later) distribution with XeLaTeX, latexmk, makeindex and Biber available on your PATH. Extract the ZIP for your degree and open a terminal in the extracted template directory.

**Windows (PowerShell):**

```powershell
.\build.ps1
```

Alternatively run `build.cmd`.

**Linux or macOS:**

```bash
bash build.sh
```

The expected result is `Mas_Thesis_TMU.pdf` or `PhD_Thesis_TMU.pdf` beside the main document. The build scripts check for compilation failures and unresolved warnings. On Overleaf, upload the degree-specific ZIP as a new project, select **XeLaTeX** as the compiler, and set the degree's main document as the Main document.

Start by editing the Persian and English information in `Attributes/`, then the abstracts and chapters in `Contents/`. Keep figures in `Figures/` and bibliography/glossary files in `Conductors/`. See the [Persian getting-started guide](docs/getting-started.md) and [repository structure](docs/repository-structure.md).

## What is included?

- Theorem, definition, lemma, proposition, corollary, example and proof environments.
- Equations, vectors, matrices, algorithms and Python code examples.
- Figures, subfigures, multi-page tables, landscape pages, appendices, glossary and index.
- Independent four-page Word submission forms for both degrees; see the [format notes](docs/official-format-1403.md).
- Automated builds for both degrees and both bibliography modes in [GitHub Actions](https://github.com/shokoofe-akbari/TMU-Thesis-Template/actions/workflows/latex.yml).

## Bibliography

The default mode in the main document is:

```tex
\providecommand{\TMUBibliographyMode}{bib}
```

This uses `Conductors/References.bib` with Biber. Change `bib` to `manual` to use `Conductors/References.tex` instead. Cite with `\cite{reference-key}` in either mode. The [bibliography guide](docs/bibliography.md) includes Persian and English examples.

## Preview

![Sample chapter with mathematical notation](docs/screenshots/chapter-sample.png)

![Sample table and case study](docs/screenshots/case-study-sample.png)

## Credits and contributions

The technical update was maintained by **Shokoofeh Akbari**. The original template authors' credits remain in the source files; see [third-party notices](THIRD_PARTY_NOTICES.md).

Please use the repository's Bug report form for reproducible problems. Do not include personal thesis information, signatures or student numbers in reports. When modifying shared LaTeX source, test both degree templates and both bibliography modes; changes to official forms or university marks need a separate PR with an official source. See [Contributing](CONTRIBUTING.md) and [Troubleshooting](docs/troubleshooting.md).

The template, original assets, bundled fonts and university materials have distinct licensing terms. Consult [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) before redistribution.
