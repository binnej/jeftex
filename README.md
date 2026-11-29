# JeFTeX: LaTeX and MathType add-in for Word

A Word task pane that converts equations between LaTeX and MathType, with a menu bar of commonly used math constructs.

> **Warning: this is a vibe-coded project.**
> Most of the code was written with an AI assistant and has not had a thorough human code review or a full test suite. It has only been tested in a limited way, and not everything has been verified in Word with MathType (see "Tested" below). Bugs are likely. Always work on a copy of your document, check converted equations visually, and do not rely on it for important documents without verifying the result.

Human here: I use this plugin often and results are thusfar good.

## Features

The pane has two tabs, **Insert** and **Convert**.

### Insert tab

#### Insert as (LaTeX, MathType, Word equation or picture)
The **Insert as** box (above the Font box) decides what the **Insert** button creates:

| Mode | What you get |
|---|---|
| LaTeX equation (default) | a picture (SVG with a PNG fallback) with the LaTeX stored in it. Not editable in MathType. |
| MathType equation | a real MathType object (`Equation.DSMT4`) with an **EMF** preview (a 600 dpi PNG if the EMF writer cannot translate the formula). Double-click it to open it in MathType. |
| Word equation | one of Word's own equations (OMML), editable with Word's equation tools. When you replace a display equation (alone in its paragraph) the new one is a display equation too. |
| Picture | a picture in the format you choose in the **Picture format** box that appears: **SVG** (with PNG fallback), **PNG** (600 dpi) or **EMF** (vector). The LaTeX is stored in the picture, so you can click it and edit it again. |

- The choice is remembered **per document** (stored in the document itself, so save the document to keep it). A document that has no stored choice starts with the mode you used last in any document (kept in localStorage, like the font).
- **Inserting** puts the equation at the cursor, places the cursor after it, and clears the text box.
- **Editing an equation**: click it once. Its LaTeX appears in the text box. This works for plugin pictures, MathType equations (read from the MathType data) and Word's own equations. Edit the LaTeX and press **Insert** to replace the equation. To insert a new equation instead, first click in the text where it should go, so no equation is selected.
  - Word equations: select the equation, or put the cursor in a display equation that is alone in its paragraph. An inline equation inside running text has to be selected.
  - Replacing a display equation keeps it centered.
- A live preview of the formula appears below the text box. Selecting another equation replaces the text box content with that equation's LaTeX.

### Convert tab
Every conversion works on all three kinds of equation (LaTeX/picture, MathType, Word) in any direction. Equations that are already in the target format are skipped.

- **Convert selected equation**: **To LaTeX equation**, **To MathType**, **To Word equation**, **To picture** (in the format chosen in the **Picture format** box at the top of the tab). Click the equation once, or select it. A cursor inside a display equation that is alone in its paragraph also works.
- **Convert all equations**: the same four buttons for the whole document. Check the result on a copy first.
- After each conversion a dialog shows how many equations were converted (and from what), how many were skipped, and which equations could not be converted and why.
- **Change the font of all equations**: pick a font and press **Apply font to all equations**. All plugin pictures are redrawn in that font (keeping their format) and the preview pictures of MathType objects are replaced (the MathType data is not touched). Word equations are not changed. The font is loaded when the pane starts, so if the font differs from the current one the pane reloads first and then applies the change.

### Symbol menu bar
Seven tabs, each with a grid of buttons showing a rendered preview:

| Tab | Contents |
|---|---|
| Structures | fraction, superscript, subscript, root, brackets, overline, vector arrow, hat, text |
| Calculus | sum, product, integral, limit, derivatives, partial derivative, nabla, infinity |
| Matrices | 2×2 and 3×3 matrices, determinant, column vector |
| Greek | lowercase and uppercase Greek letters |
| Symbols | relations, operators, arrows, logic symbols |
| Sets | the number sets ℕ, ℤ, ℚ, ℝ, ℂ (`\mathbb{N}`, `\mathbb{Z}`, `\mathbb{Q}`, `\mathbb{R}`, `\mathbb{C}`) |
| Functions | sin, cos, log, lim, det and other function names |

Click a button to insert its LaTeX into the text box. If you have text selected, it is placed where `§` appears in the template.

### Math font
Below the **Insert as** box there is a **Font** menu. It sets the font used for the preview, the palette buttons and every newly inserted equation (the picture, and the preview picture of MathType objects).

| Font | Looks like |
|---|---|
| MathJax TeX (classic) | the original MathJax font (default) |
| New Computer Modern, Latin Modern | Computer Modern (LaTeX default) |
| Termes, STIX Two | Times |
| Pagella | Palatino |
| Bonum | Bookman |
| Schola | Century Schoolbook |
| Asana | Asana Math |
| Fira | Fira (sans-serif) |

- The choice is remembered (localStorage). Changing it reloads the pane; the text box and the open tab are kept.
- Equations already in the document keep their font until they are inserted again. The LaTeX stored in them is not changed.
- Every font is set at the same size (1 em = 12 pt). The fonts are drawn as outlines inside the picture, so the font does not have to be installed on the reader's computer.
- If a font cannot be loaded (for example, no internet), the pane falls back to the default font and says so.
- The font applies to the picture only. A MathType object that you open in MathType uses MathType's own fonts.

### Rendering
- Fractions (and binomials) are always rendered at full size, so nested fractions do not shrink. The equation simply becomes larger. Sub- and superscripts remain smaller, as is standard. The LaTeX stored in the equation is not changed, so conversion to MathType still sees `\frac`.
- The pane header shows the logo (`logo_big.png`, served next to `taskpane.html`), at most 64 px high with the width in proportion. The ribbon button uses `icon.png`.
- Equations are vector graphics: every picture contains an SVG (smooth at any zoom, also in PDF export) plus a 600 dpi PNG (`PNGDPI` in `taskpane.html`) that Word only uses if it cannot show the SVG. To check, click an equation: with a working SVG, Word shows a **Graphics Format** tab, and you can zoom in without the shapes getting blurry. The SVG is simplified for Word (no nested `<svg>`, no MathJax accessibility metadata); it looks identical to MathJax's own output.
- SVG pictures need Word for Microsoft 365 or Word 2019 or later. Word 2016 (non-subscription) and some Word-on-the-web situations only show the PNG.
- Each equation picture has a nearly invisible background rectangle with a few pixels of padding, so clicking in the white space around a formula still selects it.
- Equations inserted before build 11 keep their old look until they are inserted again. Build 12 moved to MathJax 4 and sizes equations by the em instead of the x-height, so equations in the default font are about 1.5% smaller than before.

## Installation

### Easy install on Windows
Download the `windows-installer` folder and double-click **Install-JeFTeX.bat**. It copies (or downloads) `manifest.xml`, shares its folder (one administrator prompt), adds it as a trusted add-in catalog for your user, and clears Word's add-in cache. Then open Word: **Insert > Add-ins > My Add-ins > Shared Folder > JeFTeX**. Run the installer again after an update. **Uninstall-JeFTeX.bat** removes everything. The scripts are plain text, so you can read them first. They have not been tested on every Windows and Office version; if they fail, use the manual steps below.

### Manual install

1. Host `taskpane.html` at an HTTPS address. In this project that is GitHub Pages: `https://binnej.github.io/jeftex/taskpane.html`.
2. In `manifest.xml`, set the `SourceLocation` and the `bt:Url` entries to that address.
3. Load the manifest in Word:
   - **Windows**: Insert > Add-ins > My Add-ins > Shared Folder (or "Upload My Add-in").
   - **Mac**: Insert > Add-ins > My Add-ins > Upload My Add-in.
4. Open the add-in from the Home tab.

## Versioning and cache

Word caches add-ins. To see a new version:

1. Commit `taskpane.html` to GitHub and wait for GitHub Pages to finish. Check that the live page contains the new code.
2. Increase the version number and the `?v=` parameter in `manifest.xml` so Word loads the new page.
3. Close Word and clear the cache:
   - **Windows**: `%LOCALAPPDATA%\Microsoft\Office\16.0\Wef\`
   - **Mac**: the `Wef` folder under `~/Library/Containers/com.microsoft.Word/`
4. Reopen Word.

The current build appears at the bottom of the pane ("build 17"), so you can see which version is running.

## Requirements

- Word 2016 or later (Windows or Mac), or Word on the web.
- Internet access for the external libraries (Office.js, MathJax 4.1.3 with its font packages, and cfb 1.2.2 from jsDelivr).
- MathType 6.x or later to edit the objects. Testing was done with `Equation.DSMT` objects.

## Support and limitations

### MathType → LaTeX
- Supported: MathType 4 and later (MTEF v5), i.e. `Equation.DSMT` objects.
- Not supported: the old Equation Editor 3.0 (`Equation.3`). It reports "Unsupported MTEF version".
- Incomplete: some rare constructs are approximated. Check the result visually.

### LaTeX → Word equation
- Supported: fractions, binomials, roots, sub- and superscripts, sums/products/integrals with limits (the operand is the next symbol or group, as in Word's own linear format), `\lim` with limits below, brackets with `\left`/`\right`, matrices, `cases`, `aligned`/`align`, accents, bars, `\text`, `\mathrm`, `\mathbf`, the number sets (`\mathbb`), Greek letters and about a hundred common symbols.
- Not supported: other environments and rare commands. The plugin reports which construct it cannot convert and leaves that equation unchanged.

### LaTeX → MathType
- Supported: letters, digits, operators, Greek letters, symbols, fractions, roots, sub- and superscripts, brackets with `\left`/`\right`, matrices (`pmatrix`, `bmatrix`, `vmatrix`, `matrix`), accents over a single symbol, `\text`, `\mathrm`, `\mathbf`, `\overline`, `\underline`, `\sum`, `\int`, `\prod`, `\lim`, and function names.
- Not supported: `cases`, `aligned`, `\binom`, `\stackrel`, and most other environments. The plugin reports which construct it cannot convert.
- Large operators (`\sum`, `\int`) are written as a symbol with limits, not as a MathType template with limits above and below.
- `\mathbb{N}`, `\mathbb{Z}`, `\mathbb{Q}`, `\mathbb{R}`, `\mathbb{C}` (also `H` and `P`) become the Unicode characters ℕ ℤ ℚ ℝ ℂ in the Text style. Not yet verified in Word with MathType.
- `\qquad` becomes a tab, and `\,` is dropped.

### Tested
- Build 17 (insert modes, Convert tab, Word equation output): the conversion logic was tested outside Word with a simulated browser. Every kind of equation (picture, MathType, Word) was converted to every target and the result checked for well-formed XML, correct counts, and unchanged LaTeX. **Not tested in Word itself.**
- MathType → LaTeX → MathType on a document with three formulas: the binary content of the MathType objects is byte-for-byte identical to what MathType itself wrote.
- All 108 palette buttons render without errors.
- **Not yet tested** in Word with MathType: whether Word displays and edits the new objects correctly.

## Files

| File | Purpose |
|---|---|
| `taskpane.html` | The complete add-in: interface, conversion and palette in one file |
| `logo_big.png` | Logo shown at the top of the pane |
| `icon.png` | Icon for the ribbon button |
| `manifest.xml` | Word manifest with the web address and version |
| `README.md` | This file |

## Technical notes

- The binary MathType format (MTEF v5) is read and written by `mtefToTex` and `texToMtef`, both included in `taskpane.html`.
- Word's equation format (OMML) is converted by `ommlToTex`.
- The OLE container is read and written with cfb.
- The LaTeX preview is rendered with MathJax 4.1.3 (SVG). The font is chosen with `output.font`; the font files come from `@mathjax/mathjax-*-font`, pinned to the same version. Inline line breaking is switched off so that a formula is always one picture. The PNG fallback is produced via a canvas.
- The manifest uses `?v=` in the URL to bypass the cache.

## Known issues

- **EMF as a picture format** (Insert as > Picture > EMF) uses the same EMF writer as the MathType preview. Whether Word displays a loose EMF produced this way correctly has not been verified in Word. If the writer cannot translate a formula, the plugin falls back to SVG and says so.
- **Word equations written by the plugin** (Insert as > Word equation, Convert > To Word equation) have not yet been checked in Word itself. The XML is well-formed and round-trips through the plugin's own Word-equation reader, but Word may display some constructs slightly differently from MathJax.
- The dialog after a conversion is shown inside the pane, not as a separate Word window.

- Word on the web does not support all OLE objects. Test in Word for Windows or Mac first.
- The PNG preview of an inserted MathType object may look different from MathType's own rendering.
- The add-in does not work offline, because all libraries load from external servers.
