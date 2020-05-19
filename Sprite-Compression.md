Sprites can tend to take up quite a bit of room depending on how large they are. This is why the toolchain offers a way to compress your sprites to reduce their size, and then allow for extraction at run time.

#### Relevant Demo

The [graphx/sprite_compress demo](https://github.com/CE-Programming/toolchain/tree/master/examples/graphx/sprites_compress)  shows how to decompress sprites into a buffer and display them. Feel free to use it as a reference in this guide.

#### Configuring ConvPNG

To decide which sprites you wish to compress, add this line in your group:

```c
    #Compression       : zx7
```

This will tell ConvPNG to convert images using the zx7 compression method; which produces very good results.

#### Using compressed sprites

When ConvPNG compresses sprites, it appends a `_compressed` suffix to the end of your sprite name. To decompress sprites, this is the recommended way (For example, if your compressed sprite name was `apple_compressed`):

```c
    // Allocate space for the decompressed sprite
    apple = gfx_MallocSprite( 220, 240 );
    
    // decompress the sprite
    dzx7_Standard( apple_compressed, apple ); // or dzx7_Turbo
```

This allocates space to place your decompressed sprite into. Once you have successfully displayed the sprite and no longer need to use it; invoke:

```c
    free(apple);
```
Which will deallocate the space you reserved for your sprites and allow you to decompress other sprites if you desire. Be sure to try and make sure you deallocate the decompressed sprite at some point in your program.

