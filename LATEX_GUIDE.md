# LaTeX Guide – BPE Group 03

## Where to work

Each manual has its own `main.tex`. Edit the relevant file in its `chapters/` directory. Both manuals use `shared/preamble.tex` for formatting and `shared/metadata.tex` for company, process, group and authors. Each manual has a separate `metadata.tex` and `version-history.tex`.

## Build and preview

Open the repository root in VS Code. Open the relevant `main.tex` and save, or use the LaTeX Workshop command **Build LaTeX project**. Use **View LaTeX PDF** to open the result. The existing GitHub Actions workflow builds both manuals from their respective directories.

## Working with course instructions

Blue italic text is wrapped in `\instruction{...}`. Keep the instructions in the source files during editing. Set `\showinstructionsfalse` in `shared/preamble.tex` before creating the final PDFs. Verify that no placeholder diagrams, incomplete tables or draft text remain. The BPM Manual chapters 2 and 4–8 do not require exercise content according to the original template; their existing text is retained.

## Common examples

```latex
\subsection{Section title}
This is a paragraph with \textbf{bold} and \textit{italic} text.

\begin{itemize}
    \item First item
    \item Second item
\end{itemize}
```

Add images to the respective `images/` folder. Replace the `\placeholder{...}` line in the existing figure with:

```latex
\includegraphics[width=.9\linewidth]{images/my-diagram.pdf}
```

Keep the original caption. For references, add `\label{fig:my-diagram}` immediately after the caption and use `Figure~\ref{fig:my-diagram}` in the text.

In tables, `&` separates columns and `\\` ends a row. Write `\&`, `\%`, `\_`, `\#` and `\$` for literal special characters. Extend tables as necessary. If a table grows beyond one page, convert it to a multipage table or split it carefully.

## Collaboration

Pull before editing, coordinate chapter assignments, compile, stage only relevant changes, commit, pull again if needed, and push. Do not edit the shared preamble without coordinating with the group.

## Migration notes

This is a structural adaptation of the two supplied V1.6 Word templates, not a pixel-identical reproduction. A4 and Latin Modern Sans are used for portable pdfLaTeX compilation. The original BPM lifecycle EMF is retained as a reference but its conversion failed; the figure currently has a placeholder. The strategy map is an editable table rather than the original drawing. Verify the final appearance and required content against the course templates.
