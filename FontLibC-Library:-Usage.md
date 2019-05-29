`FontLibC` is an extension to `GraphX` that enables using fancier fonts than `GraphX` can natively handle.

You can find [a few pre-made fonts here](https://github.com/drdnar/ce-fonts/releases).

Features:
* Optimized text rendering
* Compatible with `GraphX` (in fact, requires `GraphX`)
* Compatible with `GraphX` double buffering
* Variable-width fonts supported
* Glyphs up to 24 pixels wide (it made for a nice optimization) and 127 pixels tall
* Supports transparent background
* Supports some fancy metrics
* Fonts can be stored in archived appvars
* You can create your fonts using a graphical font editor like [Fony](http://hukka.ncn.fi/?fony)
* Additional features like word wrap and centered text can be easily built on FontLibC

Limitations:
* Clipping is not supported; `FontLibC` cannot draw a partial glyph
* Rotating text is not supported
* Scaling is not supported (just use multiple fonts at different sizes)
* Transparent *foreground* is not supported. Though if your font is in RAM, you can invert all the bitmaps for the same effect.

# Usage Notes

`FontLibC` was designed under a "mechanism not policy" sort of philosophy. Rather than attempt to provide as many fancy features as a programmer could want, `FontLibC` tries to provide fast, basic routines that can be used to build the additional functionality you want.  For example, word-wrap is not directly provided, but can be implemented using `fontlib_SetAlternateStopCode()` and `fontlib_GetStringWidth()`.  `FontLibC` hopes to provide enough performance to be usable in games, while providing powerful enough basic features for fancy GUIs and document editors.

#### Font Properties

In addition to the obvious height property, individual fonts have a few other useful properties.

`first_glyph` specifies the first code point in the font. If you have no code points below 32 (`' '` space), then no bitmaps are stored for the first 32 code points, saving space. `total_glyphs` serves a similar purpose for omitting glyphs after your last code point. As a special case, if `total_glyphs` is `0`, then the font has 256 glyphs, not zero.

`space_above` and `space_below` add extra lines of blank space above and below, respectively, a line of text. Extra blank space between lines of text helps improve readability in large blocks of text. `space_above` and `space_below` take up no additional space in the font, and the blank space drawn is also faster to paint to the screen (especially if transparency is on!).

`weight` and `style` are used by the font selection routines for font packs. They are not directly useful outside of a font pack.

`cap_height`, `x_height`, and `baseline_height` are never read by `FontLibC`, but may be used by your own text layout routines for vertical alignment of text of different fonts.

#### Starting `FontLibC`

Like `GraphX`, you must call `gfx_Begin()` before you can use any drawing function in `FontLibC`. Additionally, you **must** use `fontlib_SetFont()` before you can do anything with `FontLibC`, as `FontLibC` does not have a built-in default font. Failing to set a font, or attempting to use `SetFont()` on a NULL pointer, will cause awful garbage to display and possibly crash the calculator.

#### Text Window and Word Wrap

`FontLibC`'s `fontlib_DrawString()` routine can help automatically confine text to appear in a given rectangular area, such as a dialog box. Natively, `FontLibC` can only wrap on a per-character basis. However, if you call `fontlib_SetAlternateStopCode(' ');`, `FontLibC` will stop printing at each space glyph. You can use `fontlib_GetLastCharacterRead()` to get a pointer to the last character read, and then use `fontlib_GetStringWidth()` to get the width of the next word to print. (Don't forget to increment the read pointer and call `fontlib_DrawGlyph()` to print the space.)

Note that `DrawGlyph()` and `fontlib_DrawInt()`/`DrawUInt()` **do not** obey the text window.

#### Colors

`FontLibC` uses the same color palette settings as `GraphX`, with the exception that it does not pay any attention to `GraphX`'s transparent color setting. `FontLibC`'s color settings are also separate from `GraphX`'s 

#### Control Codes

For more efficient processing of embedded formatting codes, `FontLibC` allows you to configure what `fontlib_DrawString()` considers a control code. Code point `\0` is always a stop code, but `FontLibC` can also be instructed to stop drawing at any code point less than what you set with `fontlib_SetFirstPrintableCodePoint()`. `fontlib_GetLastCharacterRead()` can then be used to determine what the next character in the string is, and if it's a control code, you can manually handle it. For example, you might want to use `'\1'` to switch to a bold font and `'\2'` to change text color.

See also `fontlib_SetAlternateStopCode()` and `fontlib_SetNewlineCode()`.

Note that calling `fontlib_DrawGlyph()` directly will ignore _all_ control codes; even the bitmap at code point 0 can be drawn using `DrawGlyph()`.

#### Pre-clear and Post-clear

In applications requiring scrolling text, you need to repeatedly draw different text to the same physical location on screen. `fontlib_SetNewlineOptions()` can simplify efficiently cleaning up garbage from the previously displayed text.
* `FONTLIB_AUTO_CLEAR_TO_EOL` (i.e. post-clear) will, whenever a newline is started, automatically erase all pixels to the right of the cursor before moving to the next line, clearing any garbage that may have remained there.
* `FONTLIB_PRECLEAR_NEWLINE` (i.e. pre-clear) will, after moving to the next line of text, erase all pixels on the new line. It is normally redundant to combine this with `FONTLIB_AUTO_CLEAR_TO_EOL`.

_Nota bene:_ Consider using `gfx_CopyRectangle()` to help scroll text as that will be a bit faster than redrawing due to less processing overhead.