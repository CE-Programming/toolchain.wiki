The toolchain offers the ability to debug your programs using the emulator [CEmu](https://github.com/CE-Programming/CEmu). 

Simply add `#include <debug.h>` at the top of your source file, and change `NDEBUG` to `DEBUG` within the makefile in order to build debuggable programs.  
You may need to do a clean your project first (`make clean` or `make -B`) for the debugging features to actually take effect.

## Printing to the CEmu Console

The most important command, `dbg_sprintf()` allows you to print variables and strings to the CEmu console. It uses these [format specifiers](http://www.cplusplus.com/reference/cstdio/printf/).

Here are some examples:

```c
    int var = 10;
    unsigned code = 3;
    dbg_sprintf(dbgout, "Initialized some things...\n");
    dbg_sprintf(dbgout, "var value: %d\n", var);
    dbg_sprintf(dbgerr, "PROGRAM ABORTED (code = %u)\n", code);
```

To view the output of these functions within CEmu, enable the console by going to **Docks > Console**

## Using the MAP file

The toolchain also generates a `.map` file inside of the `\bin` folder in the same place as the output file. This file can be loaded into the disassembly of your program in order to display the variables in their memory locations. Simply go to **Docks > Debugger** and select `Load...` above the disassembly to load the `.map` file.

## Other examples

Feel free to check out toolchain [debugging demo](https://github.com/CE-Programming/toolchain/tree/master/examples/debugging) in order to explore more useful debugging features that can help narrow down bugs quickly and easily in your programs.

In addition, the [debug.h](http://ce-programming.github.io/toolchain/files.html) header file includes many more useful functions for your benefit.
