If you are contributing source to the toolchain, this page is for you!

## Building on linux and macOS

These steps are only if you wish to help with development of the toolchain. 

On Linux and macOS, [wine](https://www.winehq.org) is required for building.

Clone the repo: (Note the `--recurse-submodules` option)

```
git clone --recurse-submodules https://github.com/CE-Programming/toolchain.git
```

Then use:

```
cd toolchain
make
make install
```

By default, `make install` will install into the home (~/CEdev) directory.

This is configurable with `make install PREFIX={DIFFERENT_LOCATION}`

If you wish to view a list of available makefile rules, type: `make help`

To build a release, use: `make dist`

## Building on Windows

If you are using Windows, [MinGW](http://www.mingw.org) is required for building.
You will just need `mingw32-base` and `mingw32-gcc-g++`. Be sure to add the `MinGW/bin` directory to your system's PATH variable once installed.

To build the installer, the "large strings" build of the NSIS installer is required. You can download the build [here](https://sourceforge.net/projects/nsis/files/NSIS%203/3.03/nsis-3.03-strlen_8192.zip/download?use_mirror=cytranet&download=). Extract the zip and add the root directory to your system's PATH variable.

Clone the repo: (Note the `--recurse-submodules` option)

```
git clone --recurse-submodules https://github.com/CE-Programming/toolchain.git
```

Then use:

```
cd toolchain
mingw32-make
mingw32-make install
```

By default, `mingw32-make install` will install into the root drive (C:\\CEdev) directory.

This is configurable with `mingw32-make install PREFIX={DIFFERENT_LOCATION}`

If you wish to view a list of available makefile rules, type: `mingw32-make help`

To build a release, use: `mingw32-make dist`

For releases, [NSIS](https://sourceforge.net/projects/nsis/) is required for Windows. Because of limitations of the current software; the special *Large strings* build is needed. You can find it [here](http://nsis.sourceforge.net/Special_Builds). Note also that you must configure your path variable to point to the NSIS installation directory.