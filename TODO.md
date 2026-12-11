# Glossary TODO

Open work on `firefly-glossary.adoc`. The entry-by-entry review against the
10th Anniversary rulebook and FAQ v4.1 is done.

## Formatting

- [ ] **Page breaks**: review layout options for both page sizes, such as
  preventing orphaned sentences at the top of a column and headings stranded
  at the bottom of a page or column with their content on the next. The
  document currently uses `[%breakable]` / `[%unbreakable]` on only a few
  entries; decide on a consistent approach (theme settings, per-entry blocks,
  or both).

For v1.5 this was handled with temporary per-size hacks at release time (see
"Finalizing a release" in CLAUDE.md). The options below would make that step
unnecessary.

### Findings (2026-11-21, asciidoctor-pdf 2.3.15)

Nothing below is applied yet; the user will decide later.

**Stranded headings.** As of this date: Bounty Cards and Heavy Load (Letter),
Morality (A4).

- The default theme check (`heading.min-height-after`, ~15 pt) only reserves
  room for about one line, so headings followed by a floated image (Heavy
  Load, Morality) still strand.
- `min-height-after: auto` (already in `theme-firefly.yml`, commented out)
  dry-runs the section and fixes most cases. It misses headings that *only
  just* fit (Bounty Cards in Letter, Ship Card in A4): the dry run skips its
  check when the heading itself overflows. The `[%breakable]` section option
  uses the same check, which is why Bounty Cards strands despite having it.
- Fix that worked in both sizes (still 11 pages each): `auto` in the theme
  plus a small extension, loaded with `-r ./firefly-pdf.rb` in `convert.sh`
  and in the CLAUDE.md test command. The three `[%breakable]` section markers
  then become redundant; keep the two `[%unbreakable]` blocks (Fly Action,
  Reaver Cutters).

  ```ruby
  # Asciidoctor PDF extension for the Firefly glossary.
  class FireflyPdfConverter < (Asciidoctor::Converter.for 'pdf')
    register_for 'pdf'

    # Move a heading to the next column unless two lines of text fit below it.
    # The theme's "min-height-after: auto" check misses headings that only just
    # fit, leaving them stranded at the bottom of a column.
    def arrange_heading node, title, opts
      level = opts[:level]
      needed = theme_font(:heading, level: level) { height_of_typeset_text title, inline_format: true }
      needed += (@theme[%(heading_h#{level}_margin_top)] || @theme.heading_margin_top).to_f
      needed += (@theme[%(heading_h#{level}_margin_bottom)] || @theme.heading_margin_bottom).to_f
      needed += 2 * (height_of_typeset_text 'X')
      return advance_page if cursor < needed && !scratch?
      super
    end
  end
  ```

**Single lines at column breaks** (last line of a paragraph alone at the top
of a column, or first line alone at the bottom).

- No theme setting controls this, and paragraphs ignore `[%unbreakable]`.
  Handling it in the extension (overriding `ink_prose`) got messy: list
  markers were left behind, text with inline images can't be measured, and
  it created new problems. Dropped.
- Workable fix: wrap the affected paragraph in a `[%unbreakable]` open block
  (`--` … `--`) so it moves whole to the next column; harmless in the other
  page size. Every content edit shifts these, so do it as a last pass before
  a release.
- As of this date (with the heading fix applied): Letter — Piracy Jobs
  "already have three Active Jobs.", Reaver Cutters "with pre-printed Alert
  Tokens.", the Work Action bullet "Your Firefly must be in the specified
  location…". A4 — Challenge Cards "When starting a new Job…", Illegal Jobs
  "Smuggling Jobs are always Illegal…", Outlaw Ship "…or has any Wanted Crew
  onboard.", Showdown "such as Zoë's Fight re-roll.", Solid "Harken while you
  have a Warrant."

**Finding them.** `pdftotext -bbox-layout` gives each line's position. Split
lines into the two columns by x (page width / 2), drop the footer (bottom
0.5 in), and in each column flag: a heading as the last line; a single line
before a large gap or a heading at the top; a single line after a large gap at
the bottom. Match headings by comparing the whole line with the `===` titles.
Could be kept as a small script (e.g. `check-layout.py`) if wanted.

### Alternative: HTML + CSS printed by Chrome

Keep the AsciiDoc source, but build the PDFs from asciidoctor's HTML output
instead of asciidoctor-pdf. CSS print features cover both problems above
without an extension or hand fixes:

- Headings: `h3 { break-after: avoid; }`.
- Lone lines: `orphans: 2; widows: 2;` on paragraphs and list items.
- Floated images in two columns: normal browser layout (`float: right`
  inside `columns: 2`).
- Footer ("Firefly Unofficial Glossary", "X of Y", version): `@page` margin
  boxes with `counter(page)` / `counter(pages)` (Chrome 131+).
- Page sizes: one `@page { size: … }` per size. Hyphenation: `hyphens: auto`
  with `lang="en"` (works in Chrome on macOS).

Pipeline: `asciidoctor` (HTML, with a print stylesheet that replaces
`theme-firefly.yml`; the `[.expansion]` / `[.keyword]` roles become CSS
classes) → `chrome --headless --print-to-pdf`, once per page size →
ghostscript compression as now.

Not chosen: Typst (no native text wrap around images; full source rewrite),
LaTeX (wrapfig doesn't work inside multicols), WeasyPrint / Paged.js (weaker
multi-column fragmentation across pages), Prince (commercial; free version
watermarks).

Unverified: how well Chrome breaks floated images across columns in this
document. Before committing, make a throwaway build of both sizes and compare
it with the current PDFs. Cost: a one-time port of the theme (fonts, colors,
heading boxes, expansion/keyword badges) to CSS.
