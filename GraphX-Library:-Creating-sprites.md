The graphx library provides many useful ways for working with graphics, and one of the more crucial aspects is sprite support.  
The C SDK includes [**convpng**](https://github.com/mateoconlechuga/convpng), a useful tool for converting your program graphics.  
The following will describe the basic requirements and usage to get you up and running.

## Steps

We are going to begin by taking a look at an example program to familiarize ourselves with how to run and configure convpng.

First, open the [appvar_sprites example](https://github.com/CE-Programming/toolchain/tree/master/examples/combined/appvar_sprites) within the toolchain.

Now, we navigate to the `gfx` directory within the `src` directory. There are only two files we care about; **ubuntu.png**, and **convpng.ini**. **ubuntu.png** is the sprite we wish to convert; note that with the GraphX library, sprites can only be 255x255 pixels maximum; although with memory limits it is recommended you stay well below this level.

Next, open **convpng.ini**. You will find the following lines:

    #GroupC            : logo_gfx
    #TransparentColor  : 255,255,255
    #PNGImages         :
     ubuntu

**#GroupC** tells convpng to create an includable header file for your program. If you take a look at [this line](https://github.com/CE-Programming/toolchain/blob/master/examples/gfx_sprite/src/main.c#L14), which imports the sprite reference into your program.

**#TransparentColor** tells convpng which color in the image to treat as a transparent one. The format is `R, G, B, [A]`.

**#PNGImages** The **lines** following this directive contains the `png` images that convpng should convert and add to the group. In this case there is only one image, **ubuntu.png**, that needs to be converted. Note that the extension is optional.

### Converting

Assuming you are able to already build C CE programs, type 'make gfx' instead of 'make'. You will be greeted by a screen like this one:

![Command line output of ConvPNG](http://i.imgur.com/XOUBwBa.png)

You can now `make` the project as you would any of the other examples.

### Explanation of output

Images used in the graphx library are allowed 8 bits per pixel *(8bpp)*, which allows for a total of `256` colors. As shown above, convpng was able to create a suitable palette that matches the original image `100%` with only `190` of these colors. Next, it locates the transparent color index at index 0 by default, which is the color `0xFFFF` (white).

Lastly, it prints the number of images converted and how closely the converted images align to the created palette.

convpng has many, many modifiable options, including compression of images, changing the bit depth, and altering the transparent color index, just to name a few. You can find the documentation detailed on the [readme for convpng](https://github.com/mateoconlechuga/convpng/blob/master/readme.md).
