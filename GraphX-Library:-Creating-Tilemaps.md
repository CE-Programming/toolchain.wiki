Tilemaps are highly configurable and allow for a wide range of uses. This tutorial describes how to set one up and use them.

First, navigate to the GraphX [demo 6](https://github.com/CE-Programming/toolchain/tree/master/CEdev/examples/library_examples/graphics/demo_6).

## Converting the graphics using ConvPNG
We first need a tileset of all the tiles we will be using. In demo 6, we use [this](https://github.com/CE-Programming/toolchain/blob/master/CEdev/examples/library_examples/graphics/demo_6/src/gfx/tileset.png) image. If we open `convpng.ini`, we note the line:

```c
#Tilemap           : 16,16,true
```

This tells ConvPNG that each tile is 16 pixels wide, 16 pixels high, and the `true` value creates an array of `gfx_image_t` pointers which point to each exported tile.

Simply run ConvPNG within the gfx directory to create the proper headers for the tilemap.

## The Initialization
The next step is to initialize the tilemap structure. Using structures makes it really easy to swap elements and change tiles and maps on the fly. This is done in [this](https://github.com/CE-Programming/toolchain/blob/master/CEdev/examples/library_examples/graphics/demo_6/src/main.c#L40) section of code in demo 6:

```c
    /* Initialize the tilemap structure */
    tilemap.map = tilemap_map;
    tilemap.tiles = tileset_tiles;
    tilemap.type_width = gfx_tile_16_pixel;
    tilemap.type_height = gfx_tile_16_pixel;
    tilemap.tile_height = TILE_HEIGHT;
    tilemap.tile_width = TILE_WIDTH;
    tilemap.draw_height = TILEMAP_DRAW_HEIGHT;
    tilemap.draw_width = TILEMAP_DRAW_WIDTH;
    tilemap.height = TILEMAP_HEIGHT;
    tilemap.width = TILEMAP_WIDTH;
    tilemap.y_loc = Y_OFFSET;
    tilemap.x_loc = X_OFFSET;
```

`tilemap.map`         Points to the actual data for the tilemap; 255 is the maximum tile index.

`tilemap.tiles`       Pointer to the array of `gfx_image_t` pointers that we created with ConvPNG before.

`tilemap.type_width`  Width of tiles using an enumeration. This is merely for speed, use `gfx_tile_no_pow2` if not a power of 2.

`tilemap.type_height` Heightof tiles using an enumeration. This is merely for speed, use `gfx_tile_no_pow2` if not a power of 2.

`tilemap.tile_height` Height of each tile in pixels; in this case 16.

`tilemap.tile_width`  Width of each tile in pixels; in this case 16.

`tilemap.draw_height` How many tiles high we wish to draw in the view window.

`tilemap.draw_width`  How many tiles wide we wish to draw in the view window.

`tilemap.height`      Total height of the tilemap.

`tilemap.width`       Total width of the tilemap.

`tilemap.y_loc`       Y location to draw tilemap at, measured from top left.

`tilemap.x_loc`       X location to draw tilemap at, measured from top left.

Once we have intilized our tilemap, it is a simple matter to draw it.

## Drawing the tilemap
The tilemap can be drawn using unclipped solid tiles, clipped solid tiles, unclipped transparent tiles, and clipped transparent tiles. This order is in terms of speed, the following functions are respectively:

```c
    gfx_Tilemap_NoClip(tilemap, x, y);
    gfx_Tilemap(tilemap, x, y);
    gfx_TransparentTilemap_NoClip(tilemap, x, y);
    gfx_TransparentTilemap(tilemap, x, y);
```

Where `tilemap` is a pointer to an initialized tilemap structure, `x` is the horizontal offset in pixels from the top left corner of the tilemap, and `y` is the vertical offset in pixels from the top left corner of the tilemap.