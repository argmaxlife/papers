# Repository Guidelines

## Project Structure

This repository collects concise reading notes about interesting research papers. Keep one Markdown file per paper under `notes/`, with source PDFs or other reference material under `papers/` when needed. Keep notes self-contained and link to the paper's canonical source (such as its arXiv page). Avoid duplicating a paper's full text.

## Note Naming and Structure

Name each note with the paper's arXiv identifier and a readable title, for example `notes/2101.03961-Switch-Transformer.md`. Use consistent, portable filenames: ASCII letters, digits, and hyphens; preserve the arXiv version when it matters to the note.

Use a clear title and organize the note for quick reading. A useful default structure is:

1. Paper metadata and source link
2. Problem and motivation
3. Main idea and method
4. Key results and evidence
5. Limitations, questions, and personal takeaways

Adapt the sections to the paper rather than filling them with generic summaries. Distinguish the authors' claims from your own interpretation, and cite page, section, figure, or table numbers for specific details where practical.

## Writing Style

Write notes in Markdown with descriptive headings, short paragraphs, and lists or tables when they make comparisons clearer. Explain technical terms on first use and preserve equations or notation only when they help explain the contribution. Write original summaries in your own words; quote sparingly and identify quoted material.

## Math Formatting and Preview Compatibility

Write editable LaTeX math that renders in both VS Code's built-in Markdown preview and GitHub Markdown. Do not replace formulas with images or depend on custom renderer settings, extensions, or macro definitions.

- Prefer GitHub's protected inline math delimiters: a dollar sign followed by a backtick to open, and a backtick followed by a dollar sign to close. For example, write $`\mathbf{X}_i`$. This keeps Markdown from interpreting underscores as emphasis before math rendering; ordinary `$...$` has caused this issue in these notes. The protected form is also supported by the local VS Code built-in math renderer. Use `$$` on separate lines for display math, with blank lines around display blocks. Do not use `\(...\)` or `\[...\]` as math delimiters.
- Use upright `\mathrm{}` for named functions and model operations, such as `\mathrm{softmax}`, `\mathrm{MLP}`, and `\mathrm{LN}`. Avoid `\operatorname` and `\DeclareMathOperator` as a repository compatibility convention. Standard built-in commands such as `\log`, `\exp`, and `\sin` may be used directly. Add explicit spacing where needed, for example `\mathrm{softmax}(X)` or `\mathrm{arg\,max}_{k}`; `\mathrm{}` controls the typeface but does not provide operator spacing automatically.
- Avoid the negative thin-space command `\!` in formulas. In this repository, GitHub previews have displayed it as a literal exclamation mark even when VS Code rendered it correctly. Omit this cosmetic spacing command instead of escaping it again or replacing the formula with an image: write `\mathrm{LN}\left(\mathbf{X}\right)` rather than `\mathrm{LN}\!\left(\mathbf{X}\right)`, and likewise for `\sigma` and other functions. Removing `\!` does not change the mathematical meaning; do not remove genuine factorial notation such as `n!`.
- Keep scalar variables in default mathematical italics, such as `$x$`, `$N$`, and `$d_h$`.
- Use `\mathbf{}` for Latin-letter vectors, matrices, and tensors, such as `\mathbf{x}`, `\mathbf{X}`, and `\mathbf{E}`. Define tensor shapes and use the notation consistently. Do not assume `\mathbf{}` makes Greek letters bold; preserve clearly defined Greek notation rather than introducing custom macros.
- Use `^\top` for transpose, for example `\mathbf{X}^\top`.
- Use upright `\mathrm{d}` for differentials, for example `\int f(x)\,\mathrm{d}x`.
- Use standard environments such as `aligned`, `cases`, and `bmatrix` inside display math when needed; break long equations into readable lines. Do not nest math delimiters or replace math with standalone Markdown code spans. The backticks inside protected inline math delimiters are intentional and are not standalone code spans.
- Check delimiter pairing, search changed notes for `\operatorname`, `\DeclareMathOperator`, and `\!`, and preview changed formulas in both renderers when available. If one formula exposes a compatibility issue, check the rest of the affected notes for the same pattern. Passing `git diff --check` alone does not establish rendering compatibility; report any preview that could not be checked. Treat macro restrictions as renderer-dependent, not as universal LaTeX rules.

## Development and Validation

There is no build system or automated test suite. Inspect the repository with `rg --files` and review Markdown changes with `git diff --check` and `git diff`. Before adding a note, verify its paper identity and source link, ensure there is not already a note for that paper, and check that relative links resolve. No separate test command is required.

## Commits and Pull Requests

The Git history does not establish a commit convention. Use concise imperative subjects, such as `Add Switch Transformer reading note`. A pull request should identify the paper, link its source, summarize the note's focus, and mention any structural changes. Screenshots are unnecessary for text-only notes.

## Sources and Configuration

Prefer canonical publisher or preprint sources and record enough metadata to identify the paper and version. Do not commit credentials, temporary downloads, or unrelated personal data. Keep configuration changes narrowly scoped.
