Buffering is a fancy method in order to prevent graphics from being displayed as they are being drawn. It is used primarily to eliminate visible draws which can make an application look amateurish, sluggish, or appear to flicker.

## Method 1 (Copying/Blitting)

When graphics routines are buffered, they draw offscreen (nonvisible) portion of memory, so that way the user doesn't see the partial drawing. This is accomplished in one line with the following routine; usually placed directly after calling `gfx_Begin()`:

```c
    gfx_SetDrawBuffer();
```

Once you have drawn all of your graphics for the entire screen, there are multiple ways to display it to the user. The first method is to copy (commonly refereed to as 'blitting') whatever is in the buffer to the visible screen. The simplest way is to call:

```c
    gfx_BlitBuffer();
```

Which will copy/blit the entire buffer to the screen. Alternatively, `gfx_BlitLines()` and `gfx_BlitRectangle()` and the other variations are used to specify the blitting bounds.

The second method is to swap the pointer in memory to the buffer, described below.

## Method 2 (Buffer Swapping)

This method takes a little bit more work to understand. When you swap the buffer with the screen, whatever is currently on the screen will become the graphics buffer, and whatever is in the graphics buffer will be displayed on the screen. This requires a little bit more work to handle. The code to swap the visible screen with nonvisibile buffer is:

```c
    gfx_SwapDraw();
```

What actually happens is shown below, 'graphics' is simply where the graphics routines will print to.

![Swap image explanation](http://i.imgur.com/qJeFqVS.png)

This method is really useful when you are redrawing all of the graphics each frame, and requires more work to handle if you only wish to do a partial redraw.

## Pros and Cons of Both Methods

Both of these methods are still slower than simply drawing to the main screen, but each of these techniques is for improving perceived performance, which is much more important in graphical applications.

`Blitting` Easy, simply a copy to the screen

`Swapping` Requires more programmer management (sometimes), faster than blitting