# Obsidian: Copy for email

A personal fork of Bailey Jennings' [Copy as HTML](https://github.com/jenningsb2/copy-as-html) Obsidian plugin (v1.1.3). It adds a **Copy for email** command that renders the note the way Obsidian shows it, then rewrites the HTML with inline styles that survive Gmail and other mail clients.

## Install

1. Copy `main.js` and `manifest.json` into `<your vault>/.obsidian/plugins/copy-as-html/`.
2. In Obsidian, go to Settings → Community plugins, and turn **Copy as HTML** off and on again (or restart Obsidian).

The plugin id stays `copy-as-html`, so it replaces the original plugin in place.

## Use

- **Copy for email** (command palette): copies the selection, or the whole note when nothing is selected, as email-ready HTML. Paste into a Gmail draft.
- **Copy as HTML command**: the original plain conversion, unchanged.
- **Open email style QA doc** (command palette, or Settings → Copy as HTML → Open QA doc): opens a note with one example of every style. Run Copy for email on it and paste into a draft to check everything at once. A copy of that note is in [`qa/copy-for-email-style-qa.md`](qa/copy-for-email-style-qa.md).

## What Copy for email does

- Removes frontmatter (including a BOM, Windows line endings or blank lines before it), `%% comments %%` and block ids.
- Renders in the light theme even if Obsidian is dark, and inlines the computed styles.
- Links are a saturated blue. A link that is the whole of a highlight becomes a button in the highlight's color: a full button when it sits alone on its line, a small pill inside a sentence. Text color on the button is dark or white, whichever reads better.
- A link inside a longer highlight keeps the highlight and is drawn as dark, bold, underlined text.
- Highlights keep their color (`==🔵 text==` style emoji colors included).
- `->`, `-->`, `<-`, `<->`, `=>` and `<=>` become arrows outside code.
- Inline code is a pink chip. Code blocks get a light grey card with no border, and syntax colors too pale for a light background are darkened.
- Quotes are a little larger, regular weight, grey, with a thin left bar.
- Tables get soft rounded cells. A highlighted header cell colors its column. A highlighted first cell colors its row.
- A paragraph starting with `Sources:` renders small and grey, for a sources line under a signature.

## Where to tweak

All of this lives in `main.js`, in `markdownToEmail()` (around lines 3690 to 3870). Line numbers are approximate; search for the quoted text.

| What | Search for | Notes |
|---|---|---|
| QA doc location | `var STYLE_QA_PATH` | Vault-relative path to the QA note. Change it to wherever you keep the note. |
| Body font | `const SANS` | Font stack used for all text outside code. |
| Highlight fallback colors | `const HL = {` | Used when the theme's highlight color can't be read. |
| Link color | `color:#0B5CFF` | Plain link color. |
| Highlighted-link buttons | `display:inline-block;background-color:${bg}` | Full button padding and radius; the inline pill style is the line after it. |
| Button text contrast cut-off | `lum > 0.6` | Above this brightness the button text is dark, below it white. |
| Code block card | `background-color:#F6F8FA` | Background, padding, radius and font size of code blocks. |
| Code token darkening | `if (lum > 0.45)` | How bright a syntax color can be before it gets darkened. |
| Inline code chip | `color:#d6246e` | Inline code colors. |
| Quotes | `border-left:3px solid #c9b8ff` | Bar color, size, weight and text color of quotes. |
| Tables | `border-spacing:3px` | Cell spacing, header and striped row colors follow. |
| Column and row tint strength | `tint(0.78)` | 0 is the full highlight color, 1 is white. |
| Arrow replacements | `→` | The list of text arrows and their symbols. |
| Sources line | `sources?\s*:` | Size and color of the sources line. |

After editing, run `node --check main.js`, copy `main.js` back into the vault plugin folder, and reload the plugin.

## Credit

Original plugin by [Bailey Jennings](https://twitter.com/Bailey_Jennings). The plain "Copy as HTML" command uses [showdown](https://github.com/showdownjs/showdown).
