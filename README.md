# Business Process Engineering – Group 03

Group project for the Business Process Engineering (BPE) course at FH Technikum Wien.

## Project Overview

This repository contains two documents maintained collaboratively using LaTeX and GitHub:

- Business Process Management (BPM) Manual
- Process Manual

Both documents are developed independently within the same repository.

## Technology Stack

- LaTeX – Document preparation and typesetting
- TeX Live – LaTeX distribution and compilation
- Visual Studio Code – Development environment
- LaTeX Workshop – LaTeX integration and PDF preview
- Git and GitHub – Version control and collaboration
- GitHub Actions – Automated document compilation (planned)

## Getting Started

### 1. Prerequisites

Install the following software before working on the project:

| Software | Download |
|---|---|
| Visual Studio Code | https://code.visualstudio.com/ |
| Git | https://git-scm.com/downloads |
| TeX Live | https://www.tug.org/texlive/ |
| LaTeX Workshop | VS Code Extension Marketplace |

### 2. Install TeX Live (Windows)

1. Download the Windows installer from https://www.tug.org/texlive/windows.html.
2. Run the installer.
3. Open the advanced installation settings.
4. Use the following configuration:

| Setting | Value |
|---|---|
| Installation scheme | Full scheme (everything) |
| Default paper size | A4 |
| Adjust searchpath | Enabled |
| Create all format files | Enabled |
| Install font/macro doc tree | Disabled (optional) |
| Install font/macro source tree | Disabled (optional) |
| Install TeXworks front end | Disabled |

5. Start the installation.
6. Restart Visual Studio Code once the installation is complete.

Note: The full TeX Live installation requires several gigabytes of disk space and may take a considerable amount of time.

For macOS, the recommended TeX Live distribution is MacTeX (https://www.tug.org/mactex/). Linux users can install TeX Live using their distribution's package manager or the official TeX Live installer.

### 3. Install LaTeX Workshop

Open Visual Studio Code and install the extension **LaTeX Workshop** by James Yu.

Alternatively, run the following command in the terminal:

`code --install-extension James-Yu.latex-workshop`

### 4. Verify the Installation

Run the following commands in the terminal:

`git --version`

`pdflatex --version`

`latexmk --version`

All three commands should return version information.

### 5. Clone the Repository

1. Accept the GitHub repository invitation.
2. Open the repository on GitHub.
3. Select Code → Local → HTTPS and copy the repository URL.
4. Open a terminal in your preferred project directory.
5. Run `git clone <repository-url>`.
6. Run `cd BPE-Group-03`.
7. Run `code .` to open the project in Visual Studio Code.

Shared workspace settings and extension recommendations are included in the repository. No additional manual VS Code configuration should be necessary.

## Repository Structure

| Directory | Purpose |
|---|---|
| `bpm-manual/` | BPM Manual |
| `bpm-manual/chapters/` | Individual chapters |
| `bpm-manual/images/` | Images and diagrams |
| `process-manual/` | Process Manual |
| `process-manual/chapters/` | Individual chapters |
| `process-manual/images/` | Images and diagrams |
| `templates/` | Original course templates |
| `.vscode/` | Shared workspace configuration |
| `.github/workflows/` | Automated build configuration |

Each manual has its own `main.tex` file, which serves as the entry point for compilation.

## Building the Documents

1. Open the `main.tex` file of the respective manual.
2. Save the document to trigger automatic compilation, or use `Ctrl + Alt + B` to build it manually on Windows.
3. Open the PDF preview using `Ctrl + Alt + V`.

Compiled PDFs and temporary build files are stored in the respective `build/` directories and excluded from version control.

## Collaboration Workflow

Before starting work:

`git pull`

After making changes:

1. Save your changes.
2. Compile the document and check the PDF.
3. Stage the relevant files.
4. Create a commit with a meaningful commit message.
5. Pull any new changes and resolve conflicts if necessary.
6. Push your changes to GitHub.

These operations can also be performed using the Source Control panel in Visual Studio Code.

### Project Conventions

- Always pull the latest changes before starting work.
- Commit and push regularly.
- Coordinate chapter assignments to avoid merge conflicts.
- Avoid editing the same section simultaneously.
- Keep individual chapters in separate LaTeX files.
- Use English for document content, file names and commit messages.
- Use relative paths for images and other resources.
- Do not commit generated PDFs or temporary compilation files.
- Coordinate changes to shared formatting and document layouts with the group.

## Automated Builds

Automated PDF compilation using GitHub Actions will be configured for both manuals.

## Troubleshooting

**LaTeX commands are not recognized**

Restart Visual Studio Code after installing TeX Live. If the problem persists, check whether TeX Live has been added to the system PATH.

**The document does not compile**

Open the LaTeX Workshop output panel and check the compilation log for errors.

**Merge conflicts**

Use the VS Code Merge Editor to review conflicting changes. Coordinate with the affected group member if necessary.

**Missing LaTeX packages**

Make sure the required packages are installed. The full TeX Live distribution is recommended to minimize package-related issues.