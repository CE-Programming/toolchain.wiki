Partial redraw applies when you are moving a transparent sprite around a solid background. This can be somewhat problematic, as you may not want to redraw the whole background each time. Partial redraw simply saves a copy of what is behind the transparent sprite, and draws it when the sprite moves again.

## The implementation

This may require a little more thinking tha

    // set initial sprite state
    gfx_GetSprite(behind_sprite, x, y);
    gfx_TransparentSprite(sprite, x, y);

    // wait for a keypress
    do {

        gfx_TransparentSprite(cursor, cursor_x, cursor_y);

        if (!keyg7) continue; // if no arrows pressed, skip

        gfx_Sprite(behind_cursor, cursor_x, cursor_y);

        if(keyg7 & kb_Up) {
            if ((cursor_y -= CURSOR_MOVE_AMT) < CURSOR_MIN_X) cursor_y = CURSOR_MIN_X;
            else continue;
		}
        if(keyg7 & kb_Down) {
			if ((cursor_y += CURSOR_MOVE_AMT) > CURSOR_MAX_Y) cursor_y = CURSOR_MAX_Y;
            else continue;
		}
        if(keyg7 & kb_Left) {
			if ((cursor_x -= CURSOR_MOVE_AMT) < CURSOR_MIN_Y) cursor_x = CURSOR_MIN_Y;
            else continue;
		}
        if(keyg7 & kb_Right) {
			if ((cursor_x += CURSOR_MOVE_AMT) > CURSOR_MAX_X) cursor_x = CURSOR_MAX_X;
            else continue;
		}

        gfx_GetSprite(behind_cursor, cursor_x, cursor_y);
    } while (keyg1 != kb_2nd);
