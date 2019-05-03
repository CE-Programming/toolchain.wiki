`FontLibC` is an extension to `GraphX` that enables using fancier fonts than `GraphX` can natively handle.

Features:
* Optimized text rendering
* Compatible with `GraphX` (in fact, requires `GraphX`)
* Compatible with `GraphX` double buffering
* Variable-width fonts supported
* Glyphs up to 24 pixels wide (it made for a nice optimization) and 127 pixels tall
* Supports some fancy metrics
* Fonts can be stored in archived appvars
* You can create your fonts using a graphical font editor like [Fony](http://hukka.ncn.fi/?fony)
* Additional features like word wrap and centered text can be easily built on FontLibC

Limitations:
* Clipping is not supported; `FontLibC` cannot draw a partial glyph
* Rotating text is not supported
* Scaling is not supported (just use multiple fonts at different sizes)

### Font Properties


### Starting `FontLibC`

Like `GraphX`, you must call `gfx_Begin()` before you can use any drawing function in `FontLibC`. Additionally, you **must** use `fontlib_SetFont()` before you can do anything with `FontLibC`, as `FontLibC` does not have a built-in default font. Failing to set a font, or attempting to use `fontlib_SetFont()` on a NULL pointer, will cause awful garbage to display and possibly crash the calculator.

### Text Window



### Colors


# Using a Font Pack

While using and embedded font is easy---just call `fontlib_SetFont()` directly on the pointer to the font data---, using a font pack is a bit more involved.

**WARNING: `FontLibC` caches a pointer to the font's data when you use `SetFont()`. If you do something that causes the font's data to move, that pointer becomes invalid and `FontLibC` will start displaying garbage!** For example, if a font appvar is in RAM, any operation that creates or resizes a file may invalidate the cached pointer. Simply calling `SetFont()` again will not suffice to fix this; you must also lookup the font's location again. This also applies if a font pack is archived, and you do something that causes a garbage collection cycle.

(The above warning does not apply to fonts embedded into your program, as data embedded in your program cannot get moved.)

### Opening a Font Pack the Simple Way

If you require a specific font pack with a specific appvar name, then opening a font is straight-forward:
```
#include <graphx.h>
#include <fontlibc.h>

void main(void) {
    fontlib_font_t *my_font;
    . . .
    /* Get the first font present in the font pack */
    my_font = fontlib_GetFontByIndex("MYFONT", 0);
    /* This check is important! If fetching the font fails, trying to use the font will go . . . poorly. */
    if (!my_font) {
        gfx_PrintStringXY("MYFONT appvar not found or invalid", 0, 0);
        return;
    }
    /* Use font for whatever */
    fontlib_SetFont(my_font, 0);
    . . .
}
```

### Caching a Font Pack's Address

However, accessing fonts this way triggers a slow VAT lookup for the appvar every time you call a `GetFont` routine. You can avoid this overhead---**provided you keep in mind the above warning about moving data around**---by using the `FileIOC` library to get a direct pointer to the appvar's data.

```
    ti_var_t file;
    fontlib_font_pack_t *my_font_pack;
    fontlib_font_t *my_font;
    . . .
    /* Open file */
    file = ti_open("MYFONT", "r");
    /* Throw an error if the file was not found */
    if (!my_font_pack) {
        gfx_PrintStringXY("MYFONT appvar not found", 0, 0);
        return;
    }
    my_font_pack = ti_GetDataPtr(file);
    /* Once we have the pointer, we don't need the file handle any more. */
    ti_Close(file);
    /* Just because the file exists doesn't mean it's actually a font pack */
    my_font = fontlib_GetFontByIndexRaw(my_font_pack, 0);
    if (!my_font) {
        gfx_PrintStringXY("MYFONT appvar is invalid", 0, 0);
        return;
    }
```

### Finding a Font Pack by Typeface Name

In addition to opening a font pack by appvar name, `FontLibC` also provides the special routine `fontlib_GetFontPackName()` to make it easier to search for a font pack by typeface name:
```
    char *var_name;
    char *typeface_name;
    fontlib_font_pack_t *my_font_pack;
    uint8_t *search_pos = NULL;
    while ((var_name = ti_DetectVar(&search_pos, "FONTPACK", TI_APPVAR_TYPE)) != NULL) {
        typeface_name = fontlib_GetFontPackName(var_name);
        /* Font packs can omit the name metadata property, so check for that. */
        if (!typeface_name)
            continue;
        /* Do something interesting with the typeface_name here.
           Note that a direct pointer to the name is returned, which may be archived,
           so you cannot write to the string. */
        if (!strcmp(typeface_name, "My Font")) {
            fontlib_SetFont(fontlib_GetFontByIndex(var_name, 0), 0);
            break;
        }
    }
```

### Looking at Other Font Metadata

There are no other routines for processing the other metadata fields in a font pack. However, it is not hard to process the metadata fields yourself:
```
    ti_var_t file;
    fontlib_font_pack_t *font_pack;
    int metadata_offset;
    fontlib_metadata_t *font_pack_metadata;
    char *font_pack_author;
    . . .
    /* Assume that file is the already-opened appvar of the font pack. */
    font_pack = ti_GetDataPtr(file);
    metadata_offset = font_pack->metadata;
    if (!metadata_offset)
        return; /* No metadata in the font pack, do something else here */
    ti_Seek(metadata_offset, SEEK_SET, file);
    font_pack_metadata = ti_GetDataPtr(file);
    metadata_offset = font_pack_metadata->font_author;
    if (!metadata_offset)
        return; /* No author specified */
    ti_Seek(metadata_offset, SEEK_SET, file);
    font_pack_author = ti_GetDataPtr(file);
    /* Now you have the author name string */
```

### Selecting a Font by Style

The `GetFontByStyle()` routines help you automatically select a font given a set of size and style criteria.

```
    fontlib_font_pack_t *font_pack;
    fontlib_font_t *font;
    . . .
    /* Assume font_pack already points to a valid font pack. */
    /* Get a 9 or 10 pixel tall bold, serif font that isn't monospaced and isn't italic. */
    font = fontlib_GetFontByStyleRaw(font_pack, 9, 10, FONTLIB_BOLD, FONTLIB_BOLD, FONTLIB_SERIF, FONTLIB_MONOSPACED | FONTLIB_ITALIC);
    if (!font)
        fontlib_SetFont(font, 0);
```