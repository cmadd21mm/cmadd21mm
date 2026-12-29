## From a meeting, a PDF or a codebase to Markdown

I build Mac apps and browser tools. These three turn a recording, a document or a folder of source files into notes you can edit anywhere.

**[Scribe](https://github.com/cmadd21mm/scribe)** records meetings and transcribes them on your Mac. If a decision in your notes looks wrong, jump from the timestamp to the recording and hear the original exchange. Export the notes as Markdown when you’re done. [Download the Mac app](https://github.com/cmadd21mm/scribe/releases/latest)

### Two things you can try in a browser

- **[Fit a code review into a token budget](https://cmadd21mm.github.io/contextkit/)** · In ContextKit, set the sample budget to `40`. The README fits but the source file gets skipped. Uncheck `README.md` and the source file takes its place. You can inspect the exact Markdown before copying it.
- **[Quote a passage from a PDF](https://cmadd21mm.github.io/pdftomd/)** · In PDFtoMD, change the first page to `2` in the sample. Keep the page marker so you can trace the excerpt back to its source. For a table or poem, turn off line reflow.

Both run locally in your browser. You can also download [ContextKit](https://github.com/cmadd21mm/contextkit/releases/latest/download/ContextKit.html) or [PDFtoMD](https://github.com/cmadd21mm/pdftomd/releases/latest/download/PDFtoMD.html) as a single HTML file to use offline.

[Browse all projects](https://cmadd21mm.github.io/) · [Report a file ContextKit skipped](https://github.com/cmadd21mm/contextkit/issues/new) · [Report a PDF conversion problem](https://github.com/cmadd21mm/pdftomd/issues/new)

For bug reports, a short example with fictional data helps me reproduce the problem. Please keep private files and credentials out of public issues.
