### Table of Contents
* [%f and %g in sprintf and dbg_sprintf](#float-conversion)
* [Syntax error; Identifier "var" not defined within current scope](#zds-stupid)
* [P3: Internal Error(0x83BAF1)](#zds-stupid)
* [Linking assembly files](#commandz-stupid)

<a name="float-conversion"/>

### %f and %g in sprintf and dbg_sprintf
`%f` (and others such as `%g`) are disabled due to memory constraints in the calculator. Float conversion is expensive. You can temporarily enable `%f` for your program by adding the following line in your makefile:

    USE_FLASH_FUNCTIONS := NO

This will greatly increase the size of your binary however, so it is recommended to implement a custom limited version of `%f`. Alternatively, this code will do the same thing as `%f`, but copies the output to a character array.

```c
    void float2str(float value, char *str) {
        real_t tmp_real = os_FloatToReal(value);
        os_RealToStr(str, &tmp_real, 8, 1, 2);
    }
```

<a name="zds-stupid"/>

### Syntax error; Identifier "var" not defined within current scope

#### And P3: Internal Error(0x83BAF1)

You cannot mix code and declarations in the C dialect being used, in this case C89. This means that examples such as the ones given below are technically incorrect:

```c
    const char *var = malloc(10);
    const float normal = corrected.x < 1e-2f ? 1e-2f : corrected.x;
    const float size = 0.5f * focal * xres / normal;
    const int top = (yres + size) / 2.0f;
```

You must *declare* the variables at the top of the scope (after an opening brace '{' character) before you assign anything to them:

```c
    const char *var;
    const float normal;
    const float size;
    const int top;

    //...

    var = malloc(10);
    normal = corrected.x < 1e-2f ? 1e-2f : corrected.x;
    size = 0.5f * focal * xres / normal;
    top = (yres + size) / 2.0f;
```

<a name="commandz-stupid"/>

### Linking assembly files

Assembly files and routines can be linked into a C program provided the following conditions are met:

* The file must have a `.asm` extension, and be placed at any depth in the sources directory.
* The routine must have a prototype in the corresponding C file.
* The assembly routine must be prefixed with an `_`, and have a corresponding `.def` entry in the assembly file.

Example:

Assembly file:

```asm
    .def _asm_func

_asm_func:
     ret
```

C File:

```c
void asm_func(void);
```