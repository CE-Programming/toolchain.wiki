This article assumes you have read the introduction to interrupts [here](https://github.com/CE-Programming/toolchain/wiki/Interrupts).

---

**WARNING** Due to TI's release of revision I on March 2017, interrupts are **no longer supported** nor maintained in this toolchain. This page is kept for legacy reasons.

---

## Using interrupts with the KeypadC Library

The keypad has multiple ways in which it scans, or reads, the state of the keypad. By far the most useful for interrupts is known as Mode 3, which continuously scans and updates the keypad data registers.

Let's take a look at [keypad_interrupt demo](https://github.com/CE-Programming/toolchain/tree/master/examples/keypad_interrupt).

We note that the setup for enabling and configuring interrupts is pretty much identical, except for the parts where we set **KEYBOARD_IVECT** and use the **INT_KEYBOARD** define so the interrupt controller allows the **isr_keyboard** function to execute.

The following describes some crucial sections of the code:

```c
kb_SetMode(MODE_3_CONTINUOUS);
```

The above function specifies the available keypad Mode 3, which continuously scans as discussed above.

```c
kb_EnableInt = KB_DATA_CHANGED;
```

This line is important, as it tells the keypad controller to trigger an interrupt signal if the keypad incurs a data change, which can be either a key press, or a key release.

Here is the main keypad ISR routine:

```c
void interrupt isr_keyboard(void) {
    /* Read the keypad data */
    kb_key_t key = kb_Data[kb_group_6];

    /* If [enter] or [clear] are pressed, set the flag */
    if(key & (kb_Enter | kb_Clear)) {
        exit_loop = true;
    }

    /* Must acknowledge that the interrupt occurred to clear the flag */
    int_Acknowledge = INT_KEYBOARD;
    /* Acknowledge in the keypad controller (Not technically required because interrupt controller handles signal) */
    kb_IntAcknowledge = KB_DATA_CHANGED;
}
```

The first thing done is to assign **key** the values of the group 6 keys. Next, we mask the **key** variable to check for either a **[enter]** or **[clear]** keys, and set the global variable **exit_loop** to true so we can exit the infinite loop in the background task. Finally, we acknowledge the different signals that were triggered as the comments describe above.

### Interrupts and arrow keys

For most programs, use of the arrow keys is quite important. The following template for use with the arrow keys can be quite handy, because the ISR is only called on a key press, or a key release which allows you to modify the globals directly.

```c
/* Called when user presses or releases a key */
bool pressed_up, pressed_down, pressed_left, pressed_right;
void interrupt isr_keypad(void) {
    /* Read keypad data */
    kb_key_t g7_key = kb_Data[kb_group_7];

    /* Mask out the keys to booleans */
    pressed_up      = (g7_key & kb_Up);
    pressed_down    = (g7_key & kb_Down);
    pressed_left    = (g7_key & kb_Left);
    pressed_right   = (g7_key & kb_Right);

    /* Acknowledge the signal */
    int_Acknowledge = INT_KEYBOARD;
    kb_IntAcknowledge = KB_DATA_CHANGED;
}
```