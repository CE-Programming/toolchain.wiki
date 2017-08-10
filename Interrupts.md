---

**WARNING** Due to TI's release of revision I on March 2017, interrupts are **no longer supported** nor maintained in this toolchain. This page is kept for legacy reasons.

---

In the most basic sense, interrupts are triggered when an event or peripheral sends a signal to the processor. This signal causes the processor to block execution of the current code path (generally referred to as a *background task*) and execute or preempt an interrupt service routine (ISR). An ISR is written to handle a particular signal, such as a timer or input from a keypad.

### Syntax

Interrupt service routines are written exactly like normal functions in C, except for the `interrupt` keyword following the return type for a function. For example, a function prototype for an ISR might look like this:

```c
    void interrupt isr(void);
```

Note that interrupt service routines can neither take arguments or return a value. This means that they must use some form of global variable to pass information back to the background task(s).

### Example

We begin by taking a look at the code for the [interrupt_on demo](https://github.com/CE-Programming/toolchain/tree/master/examples/interrupt_on) of the toolchain.

Notice the `#include <intce.h>` line, which includes the functions and definitions for using interrupts on the CE calculator.

Let's break down some of the core routines that are displayed in the code

***

`int_Initialize()` This routine tells the processor that we would like to use interrupts in our code. This is usually called right before you set up the interrupt vectors (described below).

`int_SetVector(ON_IVECT, isr_on)` Vectors are simply entries for different types of signals. In this case we use the ON_IVECT define, which is the signal triggered whenever the **[ON]** key is pressed on the keypad. We then set it to call the function **isr_on**.

`int_EnableConfig = INT_ON` We must tell the controller which handles all of the different interrupts that we would like the **[ON]** key signal to interrupt the processor.

`int_Enable()` After this statement, interrupts can now trigger whenever the user presses the **[ON]** key. 

`while( !exit_loop )` Normally exit_loop is false, so this statement should execute infinitely.

`int_Reset()` This function cleans up and restores the state of the interrupt controller before **int_Initialize()** was called. Be sure to call it before executing the program.

***

Let's take a look at the actual ISR itself.

```c
    /* Interrupt routine to run when the [ON] key is pressed */
    void interrupt isr_on(void) {
        /* Exit the "infinite" loop */
        exit_loop = true;
        
        /* Must acknowledge that the interrupt occurred to clear the flag */
        int_Acknowledge = INT_ON;
    }
```

As you can see from the above comments, it is necessary to tell the interrupt controller that the [ON] interrupt has been handled. Otherwise, the **isr_on** function will be continuously called, and background tasks will never be able to be executed.

### Conclusion

There are many different sources available for interrupts, this will hopefully provide a brief overview to get you started. Feel free to take a look at the core examples after demo_6, which included interrupt sources from the timers, real time clock, and others.

### Warnings when using interrupts

**ISRs should be kept as short and fast as possible.** Keep in mind that interrupts also introduce the concept of *shared resources*. Say for example your background task is drawing text to the LCD. However, what happens when an interrupt occurs right in the middle of your LCD drawing routine, and it also uses the same text routine? Depending on the structure of the routine, this might cause some issues. The preferred way to solve this is to use a global flag and handle the text drawing outside of the ISR if possible.