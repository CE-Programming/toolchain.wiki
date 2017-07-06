Partial redraw applies when you are moving a transparent sprite against a static background. This can be problematic, as you may not want to redraw the whole background each time. Partial redraw simply saves a copy of what is behind the transparent sprite, and draws it when the sprite moves again.

## The Implementation

First, we allocate room for a temporary sprite in order to store what is behind the main sprite.

Then we draw the background; after which we grab a small copy of it and draw our sprite in the same location.

Afterwards, we wait for a movement signal; if one is caught we erase the transparent sprite and update the sprite coordinates. Once our coordinates are properly updated, we can then get the background and draw the new sprite.

This summarizing can then be implemented using this somewhat pseudo code:

```c
    int x = 0;
    int y = 0;
    gfx_sprite_t *behind_sprite = gfx_MallocSprite(SPRITE_WIDTH, SPRITE_HEIGHT);

    // ...draw the background code  here...

    // set initial sprite state
    gfx_GetSprite(behind_sprite, x, y);
    gfx_TransparentSprite(sprite, x, y);

    do {
        // if we don't need to move, loop
        if (no_move) continue;

        // clear out the old sprite
        gfx_Sprite(behind_sprite, x, y);

        // ...movement code here...
        // updates x and y

        // get the new background and draw the moved sprite
        gfx_GetSprite(behind_sprite, x, y);
        gfx_TransparentSprite(sprite, x, y);
    } while (moving);
```

Of course, it is entirely up to you how you might want to handle partial redrawing, but this is one of the easier implementations.