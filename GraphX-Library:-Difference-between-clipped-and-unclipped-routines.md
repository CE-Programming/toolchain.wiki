If you have looked through the [graphx.h](https://github.com/CE-Programming/toolchain/blob/master/CEdev/include/lib/ce/graphx.h) header file, you may have noticed a lot of routines have a secondary routine suffixed with **_NoClip**, i.e. `gfx_Sprite` vs. `gfx_Sprite_NoClip`. What is the difference?

The **_NoClip** version of the routines should be used when you do not care about clipping the drawn object to fit within the window bounds. (Note that the virtual window bounds can be controlled with `gfx_SetClipRegion`; by default it is the LCD boundaries).

**_NoClip** routines generally have much better performance and are able to perform the operation quicker than their counterpart; and should try to be used in place of the clipped routines wherever possible.