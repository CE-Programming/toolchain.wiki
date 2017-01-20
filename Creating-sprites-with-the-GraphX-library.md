The GraphX library provides many useful ways for working with graphics, and one of the more crucial aspects is sprite support. The C SDK includes ConvPNG, a useful tool for converting your program graphics.  The following will describe the basic requirements and usage to get you up and running.

# Steps

We are going to begin by taking a look at an example program to familiarize ourselves with how to run and configure ConvPNG.

First, within the toolchain navigate to `examples\library_examples\graphics\demo_1`. This particular demo demonstrates how to place simple sprites on the screen, and also demonstrates rotated and scaled sprites as well, as you can observe from the [main.c](https://github.com/CE-Programming/toolchain/blob/master/CEdev/examples/library_examples/graphics/demo_1/src/main.c) source file.

Now we are going to navigate to the `gfx` directory within the `src` directory of demo_1. There are only two files we care about; **ubuntu.png**, and **convpng.ini**. **ubuntu.png** is the sprite we wish to convert; note that with the GraphX library, sprites can only be 255x255 pixels maximum; although with memory limits it is recommended you stay well below this level.

Next, open **convpng.ini**. You will find the following lines:

    #GroupC            : logo_gfx
    #TranspColor       : 255,255,255,255
    #PNGImages         :
     ubuntu

**#GroupC** tells ConvPNG to create a single includable header file in the C language for your program. If you take a look at [main.c](https://github.com/CE-Programming/toolchain/blob/master/CEdev/examples/library_examples/graphics/demo_1/src/main.c), you will notice the line `#include "gfx/logo_gfx.h"`, which imports the reference to your sprite into your program. This is because ConvPNG allows for exporting multiple groups of png files in a single pass.

**#TranspColor** tells ConvPNG which color in the image to treat as a transparent one. Because png images support transparency as well in colors, the color format is RGBA, where A is the alpha level. If your image has no transparency, you can simply leave it as 255.

**#PNGImages** The **list** following this directive contains the png images that ConvPNG should convert and add to the group. In this case there is only one image, **ubuntu.png**, that needs to be converted. Note that adding the extension is optional.

### Converting

Assuming you are able to already build C CE programs, you can simply open a command window in the `gfx` directory, type 'convpng' (without the quotes), and press enter. You will be greeted by a screen like this one:

![Command line output of ConvPNG](http://i.imgur.com/XOUBwBa.png)

You can now `make` the demo_1 project as you would any of the other examples, that is all that is required of ConvPNG. If you would like to know more, feel free to keep reading.

### Explanation of output

Images used in the GraphX library are allowed 8 bits per pixel *(8bpp)*, which allows for a total of `256` colors. As shown above, ConvPNG was able to create a suitable palette that matches the original image `100%` with only `190` of these colors. Next, it locates the transparent color index at index 0 by default, which is the color `0xFFFF` (white).

Lastly, it prints the number of images converted and how closely the converted images align to the created palette.

ConvPNG has many, many modifiable options, including compression of images, changing the bit depth, and altering the transparent color index, just to name a few. You can find the documentation detailed on the [release page of ConvPNG](https://github.com/MateoConLechuga/ConvPNG/releases/latest).

