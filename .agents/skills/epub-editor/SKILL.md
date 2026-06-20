---
name: epub-editor
description: Use this skill whenever the user wants to edit an existing EPUB file, especially to modify internal XHTML/HTML, CSS, fonts, typography, paragraph spacing, line height, indentation, title styles, embedded font references, or reader display behavior. Also use it for EPUB unpacking, inspecting OPF/manifests, safely repackaging EPUB files, and validating that the edited book still opens correctly. Trigger even when the user says casually in Chinese or English things like "改 epub", "改电子书样式", "换字体", "改行距", "epub 里的 html/css", "重新打包 epub", or "fix this ebook's formatting".
---

# EPUB Editor

Help edit existing EPUB files without breaking the package structure.

EPUB files are ZIP containers with strict conventions. Treat them as structured book projects, not ordinary archives. Preserve the original file, work in a separate extracted folder, edit the XHTML/CSS/font references deliberately, then repackage with the EPUB-specific ZIP order.

## Use This Workflow

1. Confirm the target `.epub` path and the requested visual change.
2. Make a backup copy before modifying anything.
3. Extract the EPUB into a working directory.
4. Inspect `META-INF/container.xml` to find the package document, usually `content.opf`.
5. Inspect the OPF manifest and spine to understand which XHTML, CSS, image, and font files are used.
6. Locate relevant stylesheet files and representative XHTML chapters.
7. Apply the smallest style changes that produce the requested display result.
8. Repackage the EPUB with `mimetype` first and uncompressed.
9. Verify the output by checking archive structure and, when available, using `epubcheck` or opening/rendering the book.

For detailed steps, read `references/workflow.md`.

## Editing Principles

- Prefer CSS changes over bulk XHTML changes when the goal is typography, spacing, or display style.
- Preserve semantic XHTML structure unless the user explicitly asks for structural cleanup.
- Avoid deleting manifest items unless you also update the OPF references.
- When changing fonts, check whether the EPUB embeds fonts, references web fonts, or relies on generic families.
- Keep user changes scoped. Do not rewrite the whole book unless the user asks for broad cleanup.
- Keep original assets and metadata intact unless they are part of the requested fix.

## Common Requests

### Change Body Font

Find the main CSS rule for body text, often `body`, `p`, `.calibre`, `.chapter`, or publisher-specific classes. Prefer a readable fallback stack:

```css
body {
  font-family: "Source Han Serif SC", "Noto Serif CJK SC", "Songti SC", serif;
}
```

If the user wants device fonts rather than embedded fonts, remove or override `@font-face` usage only when it is safe and explain the tradeoff.

### Improve Paragraph Layout

Use CSS first:

```css
p {
  line-height: 1.65;
  margin: 0 0 0.85em;
  text-indent: 2em;
}
```

Be careful with poetry, tables, blockquotes, notes, headings, and lists. These often need exceptions.

### Clean Publisher Styling

Publisher EPUBs often contain many generated classes. Add a final override stylesheet or append a small override section to the existing main CSS. This is usually safer than deleting many old rules.

### Repackage Correctly

The `mimetype` file must be the first file in the ZIP archive and must be stored without compression. Other files can be compressed after it.

## Output Expectations

When completing an EPUB edit, report:

- The output EPUB path.
- The main files changed.
- The visual changes applied.
- Whether validation or smoke checks passed.
- Any reader-dependent caveats, such as fonts that may be overridden by Kindle, Apple Books, or other reading apps.

## When To Ask Before Proceeding

Ask a short question if:

- The user did not provide a target EPUB file.
- The requested font is unavailable and you need to know whether to embed it or use a fallback.
- The EPUB has DRM or cannot be extracted.
- The change could remove important publisher formatting, images, footnotes, ruby text, vertical text, or math.

Otherwise, make a reasonable backup and proceed.
