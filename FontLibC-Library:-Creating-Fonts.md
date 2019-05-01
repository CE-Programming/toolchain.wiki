Fonts for use with `FontLibC` can be made with any program that can produce Windows 3.x `.FNT` resource files.

# Editor Software

[Fony](http://hukka.ncn.fi/?fony) is probably the most-used FNT editor available. It can open both `.FNT` and `.FON` files.

[mkwinfont](https://github.com/juanitogan/mkwinfont) provides some Python code for converting a text-based format to and `.FON` files; it should be trivial for someone with basic Python skills to change to code to skip the `.FON` packaging stage and directly produce a `.FNT` resource file. Useful if for some reason you think graphics are best done without the aid of any kind of graphics editor.

[VSoft's FontEdit](http://www.vsoft.nl/software/utils/win/fontedit/) is mostly just the original FontEdit included with the Windows SDK for Windows 3.x, but compiled for 32-bit Windows. A notable additional, however, is the ability to import TrueType fonts, though I haven't tested it. It cannot, however, open `.FON` files; the FNT resource(s) embedded in a `.FON` file must be extracted before FontEdit can open the font(s).

[MFE](https://github.com/drdnar/MFE) is DrDnar's own bitmap font editor. It can export `.FNT` files. It has the useful feature of allowing fully custom mapping from Unicode to your font's 8-bit code page, which makes creating mock-ups with the preview function easier.

# Using Fonts in Your Project

Once your `.FNT` file has been created, use the [`convfont` utility](https://github.com/drdnar/convfont) included with the SDK to convert the `.FNT` resource file into a format usable in your project.

There are two main ways of including a font in your project:
* directly in your program binary; or,
* in separate font pack appvar.

## Embedding a Font Directly in Your Program

Embedding a font directly in your program ensures the font will always be available, but it prevents it from being used by any other program, and bloats your program. However, it is also the easiest way to access a custom font.

