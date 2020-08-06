If you are contributing source to the toolchain, this page is for you! If you just want to *use* the toolchain, try the [releases page](https://github.com/CE-Programming/toolchain/releases/latest).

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

By default, `make install` will install into the home (`~/CEdev`) directory.

This is configurable with `make install PREFIX={DIFFERENT_LOCATION}`

If you wish to view a list of available makefile rules, type: `make help`

To build a release, use: `make release`

## Building on Windows

If you are using Windows, [MinGW](http://www.mingw.org) is required for building.
You will just need `mingw32-base` and `mingw32-gcc-g++`. Be sure to add the `MinGW/bin` directory to your system's PATH variable once installed.

To build the installer, Inno is required. You can download it [here](http://www.jrsoftware.org/isdl.php). Run the installer and be sure to add the install directory to your system's PATH variable.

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

This is configurable with `mingw32-make install PREFIX=[LOCATION]`

If you wish to view a list of available makefile rules, type: `mingw32-make help`

To build a release, use: `mingw32-make release`

## Building the LLVM branch
### Linux and macOS
Get the ez80-clang LLVM compiler:
[releases and building instructions are listed](https://github.com/jacobly0/llvm-project/wiki)<br>
Make sure the compiler is in your `$PATH` variable

Clone the llvm branch:<br>
`git clone --branch llvm --recurse-submodules https://github.com/CE-Programming/toolchain.git`

Build the llvm toolchain:<br>
```
cd toolchain
make
make install
```
This will install the toolchain into your home directory: `~/CEdev`