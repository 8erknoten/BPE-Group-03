# Business Process Engineering – Group 03

Group project for the Business Process Engineering (BPE) course at FH Technikum Wien.

**Company:** Wiener Lokalbahnen GmbH (WLB)

**Selected process:** Online Timetable Publication and Maintenance

## Project Overview

This repository contains two collaboratively maintained LaTeX documents:

- Business Process Management (BPM) Manual
- Process Manual

Both manuals share a common layout and project metadata but can be compiled independently.

## Getting Started

### 1. Prerequisites

Install the following software:

| Software | Download |
|---|---|
| Visual Studio Code | https://code.visualstudio.com/ |
| Git | https://git-scm.com/downloads |
| TeX Live | https://www.tug.org/texlive/windows.html |

A GitHub account and access to this repository are also required.

### 2. Install TeX Live

Download and launch the TeX Live installer. Open the **Advanced** installation settings.

Choose one of the following installation options:

| | Small installation | Full installation |
|---|---|---|
| Installation scheme | Small scheme | Full scheme (everything) |
| Recommended for | This group project | Long-term LaTeX use |
| Installation effort | Low | High |
| Disk space | Significantly smaller | Up to approximately 10 GB |
| Additional packages | Installed separately | Already included |

**Option A – Small installation (recommended for this project)**

The small installation with the additional packages listed below is expected to be sufficient for both manuals.

**Option B – Full installation**

If you plan to use LaTeX for future university projects, your bachelor's thesis or other academic work, consider installing the full distribution. This avoids most package-related issues in future projects but requires significantly more installation time and disk space.

For both options, use the following settings:

| Setting | Value |
|---|---|
| Default paper size | A4 |
| Adjust searchpath | Enabled |
| Create all format files | Enabled |
| Install font/macro doc tree | Disabled (optional) |
| Install font/macro source tree | Disabled (optional) |
| Install TeXworks front end | Disabled |

If you selected the small installation, open a new PowerShell terminal after installation and run:

```powershell
tlmgr install latexmk latex latex-bin babel babel-english lm geometry graphics xcolor tools caption float fancyhdr lastpage titlesec hyperref colortbl
```

The package manager automatically installs required dependencies. Additional packages can be installed later if needed.

Restart VS Code after completing the installation.

For macOS, MacTeX or BasicTeX can be used. Linux users can install TeX Live through their package manager or the official installer.

### 3. Clone the Repository

Accept the GitHub repository invitation and run:

```bash
git clone https://github.com/8erknoten/BPE-Group-03.git
cd BPE-Group-03
code .
```

Alternatively, use the **Git: Clone** command in VS Code.

### 4. Install VS Code Extensions

VS Code should automatically recommend the extensions configured in this repository.

| Extension | Purpose |
|---|---|
| LaTeX Workshop | LaTeX compilation and PDF preview (required) |
| Code Spell Checker | English spell checking (recommended) |
| GitHub Actions | Build status and workflow logs (optional) |

### 5. Verify the Installation

Open the VS Code terminal and run:

```bash
git --version
pdflatex --version
latexmk --version
```

All three commands should return version information.

## Repository Structure

```text
BPE-Group-03/
├── .github/workflows/
├── .vscode/
├── shared/
│   ├── preamble.tex
│   ├── metadata.tex
│   └── wlb-logo.png
├── bpm-manual/
│   ├── main.tex
│   ├── metadata.tex
│   ├── version-history.tex
│   ├── chapters/
│   └── images/
├── process-manual/
│   ├── main.tex
│   ├── metadata.tex
│   ├── version-history.tex
│   ├── chapters/
│   └── images/
├── .gitignore
├── LATEX_GUIDE.md
└── README.md
```

## Working with LaTeX

Open the repository root in VS Code.

Each manual has its own `main.tex` file. Individual chapters are stored in the corresponding `chapters/` directory.

### Build and Preview

| Shortcut (Windows) | Action |
|---|---|
| Ctrl + Alt + B | Build LaTeX project |
| Ctrl + Alt + V | Open PDF preview |
| Ctrl + S | Save and automatically rebuild |

The PDF preview can be displayed next to the editor and updates automatically after successful compilation.

Generated files are stored in the respective `build/` directories and excluded from version control.

### Shared Formatting

The `shared/` directory contains the common layout, company information and author details.

Avoid modifying the shared preamble without coordinating with the other group members.

For examples of LaTeX syntax, tables, figures and references, see the [LaTeX Guide](LATEX_GUIDE.md).

## Collaboration Workflow

Before starting work:

```bash
git pull
```

Edit the relevant chapter files and verify your changes using the PDF preview.

When finished:

```bash
git add <changed-files>
git commit -m "Describe your changes"
git pull --rebase
git push
```

These operations can also be performed using the Source Control panel in VS Code.

### Project Conventions

- Always pull before starting work.
- Coordinate chapter assignments.
- Avoid editing the same section simultaneously.
- Commit and push regularly.
- Use meaningful English commit messages.
- Keep generated PDFs and temporary files out of Git.
- Coordinate changes to shared formatting with the group.

## Automated Builds

GitHub Actions automatically compiles both manuals on every push and pull request. Builds can also be triggered manually.

[![Build LaTeX Documents](https://github.com/8erknoten/BPE-Group-03/actions/workflows/build.yml/badge.svg)](https://github.com/8erknoten/BPE-Group-03/actions/workflows/build.yml)

### Download the Latest PDFs

1. Open the [Build LaTeX Documents workflow](https://github.com/8erknoten/BPE-Group-03/actions/workflows/build.yml).
2. Select the latest successful workflow run on the main branch.
3. Scroll to the Artifacts section.
4. Download the BPM Manual or Process Manual.

PDF artifacts are retained for 14 days.

Local TeX Live installation is not required to download these PDFs.

## Draft and Submission Mode

Course instructions are preserved in the LaTeX source files and can be displayed or hidden centrally.

In `shared/preamble.tex`:

```latex
\showinstructionstrue
```

Displays the blue course instructions during editing.

```latex
\showinstructionsfalse
```

Hides the course instructions for submission.

Before submitting, compile both manuals and verify that no incomplete tables, placeholders or draft content remain.

## Troubleshooting

**LaTeX commands are not recognized**

Restart VS Code and check whether TeX Live has been added to the system PATH.

**Missing LaTeX packages**

Install the missing package using:

```bash
tlmgr install <package-name>
```

**Compilation fails**

Check the LaTeX Workshop output panel or the GitHub Actions build logs.

**Merge conflicts**

Coordinate with the affected group member and use the VS Code Merge Editor to resolve conflicting changes. Do not overwrite another group member's work.