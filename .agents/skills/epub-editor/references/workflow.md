# EPUB Editing Workflow

This reference gives the practical steps for editing existing EPUB files, especially XHTML, CSS, fonts, and display styles.

## EPUB Structure

An EPUB is a ZIP archive. Common contents:

- `mimetype`: must contain `application/epub+zip`, must be first in the archive, and must not be compressed.
- `META-INF/container.xml`: points to the package document.
- `content.opf` or another `.opf`: lists metadata, manifest items, spine reading order, and sometimes guide/nav references.
- XHTML files: book chapters or sections.
- CSS files: typography and layout rules.
- Font files: often `.otf`, `.ttf`, `.woff`, or `.woff2`.
- Navigation: EPUB 3 usually has `nav.xhtml`; EPUB 2 often has `.ncx`.

## Safe Process

1. Create a backup:

   ```powershell
   Copy-Item -LiteralPath "book.epub" -Destination "book.original.epub"
   ```

2. Extract to a clean work folder. Use a tool that preserves filenames reliably. EPUBs are ZIP files, so standard ZIP tools work for extraction.

3. Read `META-INF/container.xml` and locate the OPF path. Example:

   ```xml
   <rootfile full-path="OEBPS/content.opf" media-type="application/oebps-package+xml"/>
   ```

4. Inspect the OPF manifest:

   - Find CSS files: `media-type="text/css"`.
   - Find XHTML files: `application/xhtml+xml`.
   - Find fonts: `font/otf`, `font/ttf`, `application/font-sfnt`, `application/vnd.ms-opentype`, `font/woff`, `font/woff2`.
   - Check the spine to identify actual reading-order documents.

5. Inspect a few representative chapters:

   - First content chapter.
   - A chapter with headings.
   - A page with notes, quotes, tables, images, or poetry if present.

6. Modify CSS first. Prefer appending an override block near the end of the main stylesheet:

   ```css
   /* Reader style overrides */
   body {
     font-family: "Source Han Serif SC", "Noto Serif CJK SC", "Songti SC", serif;
     line-height: 1.65;
   }

   p {
     margin: 0 0 0.85em;
     text-indent: 2em;
   }
   ```

7. Add exceptions for content that should not be indented:

   ```css
   h1, h2, h3, h4, h5, h6,
   blockquote p,
   li p,
   td p,
   th p,
   .poem p,
   .verse p,
   .no-indent {
     text-indent: 0;
   }
   ```

8. Repackage with the EPUB ZIP rule:

   - Add `mimetype` first with no compression.
   - Add all other files after it with normal compression.

   PowerShell often delegates ZIP creation to .NET or external tools, but not every method gives enough control over compression and order. If available, prefer a ZIP utility that supports storing one file uncompressed first. With 7-Zip installed:

   ```powershell
   7z a -tzip "edited.epub" "mimetype" -mx=0
   7z a -tzip "edited.epub" "*" -xr!"mimetype" -mx=9
   ```

   Run those commands from inside the extracted EPUB root folder.

## Font Strategy

### Use Device Fonts

Good when the user wants simple, portable display and does not need exact typography:

```css
body {
  font-family: "Source Han Serif SC", "Noto Serif CJK SC", "Songti SC", serif;
}
```

Reader apps may override fonts. Mention this caveat if exact font display matters.

### Use Embedded Fonts

Good when exact display matters. Steps:

1. Place the font file in a folder such as `OEBPS/fonts/`.
2. Add it to the OPF manifest if missing.
3. Add `@font-face` in CSS with a relative path from the CSS file.
4. Reference the font-family in body or relevant classes.

Example:

```css
@font-face {
  font-family: "BookSerif";
  src: url("../fonts/BookSerif.otf");
}

body {
  font-family: "BookSerif", serif;
}
```

Check font licensing before embedding fonts.

## Common CSS Fixes

### Body Text

```css
body {
  line-height: 1.6;
  widows: 2;
  orphans: 2;
}
```

### Paragraphs

```css
p {
  margin-top: 0;
  margin-bottom: 0.75em;
  text-indent: 2em;
}
```

### Headings

```css
h1, h2 {
  font-weight: 700;
  line-height: 1.3;
  margin: 1.4em 0 0.8em;
  text-indent: 0;
}
```

### Images

```css
img {
  max-width: 100%;
  height: auto;
}
```

### Tables

```css
table {
  max-width: 100%;
  border-collapse: collapse;
}

td, th {
  vertical-align: top;
}
```

## XHTML Editing Notes

- EPUB XHTML must remain well-formed XML-like markup.
- Keep namespace declarations intact.
- Do not use HTML-only shorthand that breaks XML parsing.
- Preserve IDs used by the table of contents, notes, cross-references, or annotations.
- If cleaning generated classes, verify that CSS selectors and navigation links still work.

## Validation Checklist

Before returning the edited EPUB:

- `mimetype` exists at the archive root.
- `mimetype` is the first ZIP entry and uncompressed.
- `META-INF/container.xml` exists.
- The OPF file referenced by `container.xml` exists.
- CSS files referenced by XHTML exist.
- Font files referenced by CSS exist or have been intentionally removed.
- OPF manifest references exist on disk.
- XHTML files remain well-formed enough for readers.
- The edited EPUB opens in at least one available reader or passes `epubcheck` if available.

## Suggested Naming

Do not overwrite the original file. Use an output name such as:

- `book.edited.epub`
- `book.font-style.epub`
- `book.typography-fixed.epub`

## Reporting Template

Use this concise structure in the final response:

```text
Edited EPUB: <path>
Changed files: <list>
Applied: <style/font/layout changes>
Checked: <validation or smoke checks>
Caveats: <reader/font notes, only if relevant>
```
