# Firefly Unofficial Glossary

An AsciiDoc reference glossary for _Firefly: The Game_ and all expansions,
built into Letter and A4 PDFs. Source: `firefly-glossary.adoc`. Ongoing review
work is tracked in `TODO.md`.

## Building

- `./convert.sh` builds both `firefly-glossary-letter.pdf` and
  `firefly-glossary-a4.pdf` (both gitignored). Requirements are in README.md
  (text-hyphen, ghostscript, rghost). Without rghost + ghostscript the PDFs are
  ~3 MB instead of ~0.5 MB.
- To test without touching the real outputs, build into a scratch directory:
  `asciidoctor-pdf -a pdf-fontsdir="fonts;GEM_FONTS_DIR" --theme theme-letter.yml firefly-glossary.adoc -o <scratch>/test.pdf`.
- Fonts, colors and `font_size` live in `theme-firefly.yml`;
  `theme-letter.yml` / `theme-a4.yml` only set the page size.
- Release PDFs (`firefly-glossary-*-vX.Y.pdf`) are committed by the user. See
  "Finalizing a release" below for how they're made.

## Finalizing a release

asciidoctor-pdf can strand a heading at the bottom of a column or leave one
line of a paragraph alone at a column break. Where this happens moves with
every content edit and differs between Letter and A4, so it's fixed with
temporary layout hacks per page size at release time (method used for v1.5):

1. Finish all content changes and set `:revnumber:`.
2. **Letter:** build to a scratch directory and check every column break,
   both with a script and by looking at every page (`pdftoppm -r 50`). The
   script uses `pdftotext -bbox-layout`; see the formatting findings in
   `TODO.md` for how it works. Fix one problem at a time from the top,
   rebuilding after each, since each fix shifts everything after it:
   - Stranded heading: `[%breakable]` above the `===` line. If the heading
     only just fits, that check misses it; use a column break instead
     (`[.column]` then `<<<`, before the section).
   - Lone line: wrap the paragraph (or a list with its lead-in line) in a
     `[%unbreakable]` open block (`--` … `--`). If it's the first paragraph
     of an entry, also add `[%breakable]` to the section so the heading moves
     with it.
   - Mark every hack with `// LETTER vX.Y HACK: remove after release`.
3. Build the release PDF with the same command as `convert.sh` (with
   `-a optimize` and `GS` set) to `firefly-glossary-letter-vX.Y.pdf`, and
   re-check it.
4. Remove all Letter hacks, then repeat steps 2–3 for **A4** (marker
   `// A4 vX.Y HACK`), output `firefly-glossary-a4-vX.Y.pdf`.
5. Remove the A4 hacks. Check that `git diff` shows no leftover
   `breakable` / `--` / `HACK` lines.

## Rule sources

- Primary: `~/Mike/Gaming/Firefly/Rules/Firefly_10th_Rules_03-05-26.pdf` (10th
  Anniversary rulebook: base game plus every expansion). The glossary doesn't
  cover the Flying Solo rules.
- **FAQ v4.1**: `~/Mike/Gaming/Firefly/Rules/Firefly_FAQ_v4.1.pdf`. The FAQ
  rulings are not folded into the 10th rulebook, so check both.
- Older rulebooks are in `~/Mike/Gaming/Firefly/Old Rules/`. The 10th
  rulebook's wording wins; use the old ones only for rules it dropped.
- Extract text with `pdftotext` (poppler is installed). It misses some columns
  of the 10th rulebook, so render the page image (`pdftoppm`) before deciding
  a rule is missing.
- Check proposed wording against the rules, and cite the source (rulebook and
  page) when suggesting a change. Use the official rulebook terms (e.g.
  "Subjective", not "Morally Subjective").

## Scope

- The glossary is a quick reference used during play: players look up a rule
  or situation by name, read the entry, and get back to the game. It doesn't
  need to cover every rule and edge case. Add what players are likely to look
  up mid-game, not everything the rulebook says.
- Players find entries by heading, so a rule belongs under the name they would
  think to look for (usually the rulebook or card term).
- Leave out setup-only options and variants (e.g. the Unique Ship Upgrades and
  the "Gorrammit!" dice).
- Rules for specific ships (Series 4, Restless Sole) go under **Ship Card**,
  not in their own entries.

## How entries should be written

- **Self-contained:** each entry should answer the follow-up questions people
  will have, pulling in relevant facts from other entries instead of making
  readers jump. The "Illegal Jobs" entry is the model.
- Don't add a sentence the existing wording already implies (e.g. "Each
  Lawman pays…" already means the bonuses add together).
- **Accurate, clear and concise:** look for places to shorten. Cut flavor text
  that carries no rules.
- Follow the README style guide: second person ("you"), spell out single-digit
  numbers except die rolls, and repeating information across entries is fine.
- Entries are alphabetical. Pointer entries (`See *X*.`) are only worth adding
  when the target isn't right next to them alphabetically.
- **Bold** marks a cross-reference and must match an existing heading
  (plurals and verb forms are fine). Un-bold terms that have no entry.
- No Related Topics lines: fold the content into the entry, with bold
  cross-references.
- Expansion-only rules start with a tag such as `[.expansion]#Pirates#`. The
  tags are `BlueSun`, `Kalidasa`, `Crime`, `Pirates` and `Flying`; untagged
  means the base game.
- Quotes use the curly-quote syntax `"`text`"`; write `’Verse` with a right
  single quote. An apostrophe right after a bold term renders straight, so
  write `*Contact*’s`, not `*Contact*'s`.
- Keep source lines wrapped at about 80 columns, and re-wrap a paragraph after
  editing it.

## Working with the user

- For each review item, propose before editing: a before/after table with the
  added text in **bold**, the source cited, and any optional extras listed
  separately so they can be accepted or dropped on their own. Wait for
  approval.
- After applying, check off the `TODO.md` item. If the user decides against a
  change, check it off with a one-line note saying why.
- The user commits changes themselves as the work goes along. Don't commit,
  and don't keep reminding them that changes are uncommitted.
