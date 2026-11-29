<p align="center"><img src="logo_big.png" alt="JeFTeX" height="90"></p>

# LaTeX, MathType and Word equations in one Word add-in

[![Slideshow preview](slideshow/slideshow.gif)](https://binnej.github.io/jeftex/slideshow/)

## JeFTeX salespitch

Please take this sales pitch with a grain of salt. 

#### With this plugin, you can generate equations in word. "Uhm, does word need yet another equation editor?" "What's wrong with the built-in one?" Well it depends on who you ask. Which type are you?

**LaTeX devotee:** LaTeX formulas are the only way you typeset formulas. Good news! With this plugin you can enter LaTeX formulas in the LaTeX syntax. Even better, the equations are rendered as if it were a LaTeX document. The resulting images are in svg format, so no ugly pixelation. Want to change the formula? Just click on the image and change it. Forgot some obscure LaTeX syntax? Go through the buttons on the top. Chances are there is a nice button waiting for you.

**Mathtype devotee:** No no no no, LaTeX... this is the 21st century and the third milennium has started a few decades ago. Who on earth does not use a *wysiwyg* editor for formulas? What's next, editing documents in vi or emacs? The eighties called, they want their workflow back. Well... You probably have some stubborn colleague (the chill out type from below?), that does not want to pay a license fee for the beautiful mathtype word plugin. Greedy bastard! Well, point him to this plugin. Now he can generate and edit Mathtype equations. It is not as good as the real plugin, but for basic stuff this works great. It probably is all the chill out will use in his lifetime anyway.

**Chill out type:** My God people, just use the built in word-equation editor for Christ's sake! Sure it has some quirks, but it works! Why make it difficult? Knob heads! It even processes LaTeX syntax these days. Indeed mr Chill, very annoying, but if you use this tool you can convert all those knob-head-equations back to the way everything is intended to be. Word equations everywhere. Simple, beautiful and functional. Ship the document to someone who does not use this big beautiful plugin and they can join in the editing fun.  

**Formulas are pretty type:** Oh look, weird letters and shapes! It is pretty, isn't it? Especially for you this tool has a feature to generate the formulas as PNG and SVG image format. It actually is the same setup as the one made for the LaTeX devotee, but it just says "make png" or make "svg". This tool is vibe coded. The Ai was very confused when I requested this feature, but I just know someone will find this useful some day. It is a fallback in case something goes wrong. Print not looking as it should be? Not sure it will make any difference, but you can try. 

This tool is ideal for teams with different opinions. One plugin to rule them all! Use your favorite formula style in word! This, ladies and gentlemen, is the holy grail of formula-editing. Download it now! If you download it fast, you will get the conversion features for free! Want to convert all formulas from LaTeX to Mathtype? Press a button! Want to change it all to word equation? One button does it all. Have an annoyning colleague who insists on whatever mode? One click and he can convert it to the most soothing format of his choice. World peace is achieved with small steps, people! Want world peace? Download NOW!

Great, I hope you enjoy this plugin. This is a vibe coded project. It is a cherrished hobby project of mine. Handle with care though! I used it extensively on simple formulas in extensive documents. It has become pretty stable and usefull. Not sure if you want to use this on your PHD though. If you are adventurous though, be my guest. 

... based on this last paragraph, which type am I? 

Wrong ;-)

Cheers!

Binnej

 # Start of AI generated readme.md 


> **Warning: this is a vibe-coded project.**
> Most of the code was written with an AI assistant and has not had a thorough human code review or a full test suite. It has only been tested in a limited way, and not everything has been verified in Word with MathType (see "Tested" below). Bugs are likely. Always work on a copy of your document, check converted equations visually, and do not rely on it for important documents without verifying the result.

---

**Type LaTeX in Word. Get beautiful equations. Share them with anyone, whatever equation tool they use.**

JeFTeX is a task pane for Microsoft Word. You type (or click together) a formula in LaTeX, and it ends up in your document as the kind of equation *you* want: a crisp vector picture, a real MathType object, or one of Word's own equations. Later you can change your mind and convert one equation, or the whole document, to any of the others.

## Why you might want this

- **Interoperability with MathType users.** Your co-author, supervisor or publisher uses MathType? Insert your formulas as real MathType objects (`Equation.DSMT4`) that they can double-click and edit. Got a document full of MathType equations and want to work in LaTeX? Convert them to LaTeX equations in one click.
- **Beautiful LaTeX formulas.** Equations are drawn by MathJax 4 as vector graphics (SVG, with a PNG fallback), in a font of your choice: classic MathJax TeX, Computer Modern, Times-like, Palatino-like and more. They stay sharp when you zoom and in PDF export, and the font does not have to be installed on the reader's computer.
- **Go all-in on Word equations.** A fan of Word's native equation editor? Type in LaTeX, insert as a Word equation, or convert every MathType and picture equation in your document to Word equations in one go.
- **Very flexible.** Four insert modes, conversion in every direction, and a font switch for the whole document. Edit any equation again by clicking it, whatever it is stored as.
- **Fast.** A symbol palette with rendered previews (Greek letters, sets, relations, matrices, calculus...) means you do not have to remember every command.

## What it can do

### Insert an equation in the format you want
Pick **Insert as** and press **Insert**:

| Mode | What you get |
|---|---|
| **LaTeX equation** (default) | a vector picture (SVG with a PNG fallback) with the LaTeX stored in it |
| **MathType equation** | a real MathType object with a vector (EMF) preview. Double-click it to edit in MathType. |
| **Word equation** | one of Word's own equations, editable with Word's equation tools |
| **Picture** | a picture in the format you choose: **SVG**, **PNG** (600 dpi) or **EMF**. The LaTeX stays inside, so you can still edit it. |

The mode is remembered **per document** (in the document itself). A document without a stored choice starts with the mode you used last.

### Click an equation to edit it
Click any equation once and its LaTeX appears in the text box, with a live preview. This works for JeFTeX pictures, for MathType equations (the LaTeX is reconstructed from the MathType data) and for Word's own equations. Edit, press **Insert**, and the equation is replaced (a centered display equation stays centered).

### Convert between all formats
The **Convert** tab works on all three kinds of equation, in any direction:

- **Convert selected equation**: to LaTeX equation, to MathType, to Word equation, to picture.
- **Convert all equations**: the same four options for the whole document. A dialog afterwards shows how many equations were converted, how many were skipped and which ones could not be converted, and why.
- **Change the font of all equations**: changed your mind about the font? Pick another one and redraw every equation in the document.

### Symbol palette
Seven tabs of buttons with a rendered preview. Click one to put its LaTeX in the text box. If you have text selected, it is placed where `§` appears in the template.

| Tab | Contents |
|---|---|
| Structures | fraction, superscript, subscript, root, brackets, overline, vector arrow, hat, text |
| Calculus | sum, product, integral, limit, derivatives, partial derivative, nabla, infinity |
| Matrices | 2×2 and 3×3 matrices, determinant, column vector |
| Greek | lowercase and uppercase Greek letters |
| Symbols | relations, operators, arrows, logic symbols |
| Sets | the number sets ℕ, ℤ, ℚ, ℝ, ℂ (`\mathbb{N}`, `\mathbb{Z}`, `\mathbb{Q}`, `\mathbb{R}`, `\mathbb{C}`) |
| Functions | sin, cos, log, lim, det and other function names |

### Math font
The **Font** menu sets the font for the preview, the palette and every newly inserted equation.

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

All fonts are drawn at the same size (1 em = 12 pt). The choice is remembered. If a font cannot be loaded (for example, no internet), the pane falls back to the default font and says so. The font applies to pictures only: a MathType object that you open in MathType uses MathType's own fonts, and Word equations use Word's math font.

## Install

### Easy install on Windows (recommended)
The repository contains three batch files. Download the `windows-installer` folder (or the whole repository) and:

1. Double-click **`Install-JeFTeX.bat`**. It runs `Install-JeFTeX.ps1`, which:
   1. puts `manifest.xml` in `C:\ProgramData\JeFTeX` (copied from next to the script, or downloaded from GitHub Pages),
   2. shares that folder (one administrator prompt), because Word only accepts a network path as a trusted add-in catalog,
   3. adds the share as a trusted add-in catalog for your user (registry, `HKCU`),
   4. clears Word's add-in cache.
2. Open Word: **Insert > Add-ins > My Add-ins > Shared Folder > JeFTeX > Add**. JeFTeX appears on the Home tab.
3. To update later, run the installer again.

**`Uninstall-JeFTeX.bat`** removes everything the installer added. **`clear_word_cache.bat`** only clears Word's add-in cache (close Word first), which is handy when a new version does not show up.

The scripts are plain text, so you can read them first. Close Word before running them. They have not been tested on every Windows and Office version; if they fail, use the manual steps below.

### Manual install
1. Host `taskpane.html` (and `logo_big.png`) at an HTTPS address. In this project that is GitHub Pages: `https://binnej.github.io/jeftex/taskpane.html`.
2. In `manifest.xml`, set the `SourceLocation` and the `bt:Url` entries to that address.
3. Load the manifest in Word:
   - **Windows**: Insert > Add-ins > My Add-ins > Shared Folder (or "Upload My Add-in").
   - **Mac**: Insert > Add-ins > My Add-ins > Upload My Add-in.
4. Open the add-in from the Home tab.

### Requirements
- Word 2016 or later (Windows or Mac), or Word on the web. The easy installer is for Windows only.
- Internet access: the libraries (Office.js, MathJax 4.1.3 with its font packages, cfb 1.2.2) load from external servers, so the add-in does not work offline.
- MathType 6.x or later, only if you want to edit MathType objects.
- SVG pictures need Word for Microsoft 365 or Word 2019 or later. Word 2016 (non-subscription) and some Word-on-the-web situations only show the PNG.

### Updating and the Word cache
Word caches add-ins. To see a new version:

1. Commit `taskpane.html` to GitHub and wait for GitHub Pages to finish. Check that the live page contains the new code.
2. Increase the version number and the `?v=` parameter in `manifest.xml`.
3. Close Word and clear the cache (`clear_word_cache.bat`, or delete the contents of `%LOCALAPPDATA%\Microsoft\Office\16.0\Wef\` on Windows, or the `Wef` folder under `~/Library/Containers/com.microsoft.Word/` on Mac).
4. Reopen Word.

The current build is shown at the bottom of the pane ("build 17").

## Support and limitations

### MathType → LaTeX
- Supported: MathType 4 and later (MTEF v5), i.e. `Equation.DSMT` objects.
- Not supported: the old Equation Editor 3.0 (`Equation.3`). It reports "Unsupported MTEF version".
- Incomplete: some rare constructs are approximated. Check the result visually.

### Word equation → LaTeX
- Supported: fractions, roots, sub- and superscripts, sums and integrals with limits, brackets, matrices, cases, functions (`sin`, `lim`, ...), accents, bars, Greek letters, common symbols. Unknown constructs are converted as far as possible.

### LaTeX → Word equation
- Supported: fractions, binomials, roots, sub- and superscripts, sums, products and integrals with limits (the operand is the next symbol or group, as in Word's own linear format), `\lim` with limits below, brackets with `\left`/`\right`, matrices, `cases`, `aligned`/`align`, accents, bars, `\text`, `\mathrm`, `\mathbf`, the number sets (`\mathbb`), Greek letters and about a hundred common symbols.
- Not supported: other environments and rare commands. The plugin reports which construct it cannot convert and leaves that equation unchanged.

### LaTeX → MathType
- Supported: letters, digits, operators, Greek letters, symbols, fractions, roots, sub- and superscripts, brackets with `\left`/`\right`, matrices (`pmatrix`, `bmatrix`, `vmatrix`, `matrix`), accents over a single symbol, `\text`, `\mathrm`, `\mathbf`, `\overline`, `\underline`, `\sum`, `\int`, `\prod`, `\lim`, function names, and `\mathbb{N}`, `\mathbb{Z}`, `\mathbb{Q}`, `\mathbb{R}`, `\mathbb{C}` (as Unicode characters in the Text style).
- Not supported: `cases`, `aligned`, `\binom`, `\stackrel`, and most other environments. The plugin reports which construct it cannot convert.
- Large operators (`\sum`, `\int`) are written as a symbol with limits, not as a MathType template with limits above and below.
- `\qquad` becomes a tab, and `\,` is dropped.

### Tested
- MathType → LaTeX → MathType on a document with three formulas: the binary content of the MathType objects is byte-for-byte identical to what MathType itself wrote.
- All palette buttons render without errors.
- Build 17 (insert modes, Convert tab, Word equation output): the conversion logic was tested outside Word with a simulated browser. Every kind of equation (picture, MathType, Word) was converted to every target and the result checked for well-formed XML, correct counts, and unchanged LaTeX.
- **Not yet tested** in Word with MathType: whether Word displays and edits the new MathType objects correctly. **Not yet tested in Word**: the Word equations and loose EMF pictures written by build 17.

### Known issues
- Word on the web does not support all OLE objects. Test in Word for Windows or Mac first.
- The PNG preview of an inserted MathType object may look different from MathType's own rendering.
- EMF as a picture format uses the same EMF writer as the MathType preview. If the writer cannot translate a formula, the plugin falls back to SVG and says so.
- Word equations written by the plugin round-trip through the plugin's own reader, but Word may display some constructs slightly differently from MathJax.
- The dialog after a conversion is shown inside the pane, not as a separate Word window.
- The add-in does not work offline.

## Technical summary

- **One file.** `taskpane.html` contains the interface, the converters and the palette. There is no build step.
- **Rendering.** LaTeX is rendered by MathJax 4.1.3 (SVG output). The font is chosen with `output.font`; the font files come from `@mathjax/mathjax-*-font`, pinned to the same version. Inline line breaking is switched off so a formula is always one picture. Fractions and binomials are always rendered at full size, so nested fractions do not shrink; the stored LaTeX is unchanged. The SVG is simplified for Word (no nested `<svg>`, no accessibility metadata), and a 600 dpi PNG fallback is produced via a canvas (`PNGDPI`). Each picture has a nearly invisible background rectangle so clicking the white space around a formula selects it.
- **Where the LaTeX is stored.** In the alt text of the picture (`TEX:` prefix). MathType objects are read from the MTEF data inside the OLE object; Word equations are read from their OMML.
- **MathType format.** The binary MathType format (MTEF v5) is read and written by `mtefToTex` and `texToMtef`. The OLE container is read and written with cfb. The preview picture of a MathType object is an EMF (vector), made by `toEmf` from the equation's SVG, or a 600 dpi PNG if the EMF writer cannot translate the formula.
- **Word format.** OMML is read by `ommlToTex` and written by `texToOmml`. Both `texToMtef` and `texToOmml` use the same LaTeX parser (`parseTex`).
- **Conversion.** One converter (`convertPkg`) finds every equation in an OOXML package (pictures, MathType objects, Word equations) and converts it to the target kind. Selection and whole-document conversion both use it.
- **Settings.** The insert mode and picture format are stored in the document (`Office.context.document.settings`) and in `localStorage` (last used). The font is stored in `localStorage`.
- **Caching.** The manifest uses `?v=` in the URL to bypass Word's cache.

## Files

| File | Purpose |
|---|---|
| `taskpane.html` | The complete add-in: interface, conversion and palette in one file |
| `manifest.xml` | Word manifest with the web address and version |
| `logo_big.png` | Logo shown at the top of the pane and in this README |
| `icon.png` | Icon for the ribbon button |
| `Install-JeFTeX.bat`, `Install-JeFTeX.ps1` | Easy installer for Windows |
| `Uninstall-JeFTeX.bat` | Removes everything the installer added |
| `clear_word_cache.bat` | Clears Word's add-in cache |
| `docs/screenshot.png` | Screenshot used in this README |
| `README.md` | This file |
