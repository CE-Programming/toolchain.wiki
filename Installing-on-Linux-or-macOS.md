Installing on linux and mac takes a little bit of work, so be sure to follow along closely.

Be sure that you have [wine](https://www.winehq.org) properly installed before continuing, as some of the build tools used are only available for Windows. A guide for installing wine on macOS is available [here](https://www.davidbaumgold.com/tutorials/wine-mac/#part-1:-install-homebrew).

Assuming you have downloaded the proper archive from the [releases](https://github.com/CE-Programming/toolchain/releases/latest), extract the archive somewhere close to the root directory, preferably your home (~) directory (but it can be elsewhere, like /opt/). Ensure there are **no spaces** in the path itself.

Next, we have to add a few variables that tell the OS where to look for the building materials. To do this, we must edit some files.

1. Export an environment variable `CEDEV`, linked to the CEdev folder, i.e. (`~/CEdev`)
<br />instructions on how to do that on: **[linux](http://unix.stackexchange.com/a/117470), [mac](http://stackoverflow.com/a/7502061/378298)**

2. Append and export the `PATH` environment variable using the toolchain's `bin` folder, i.e. (`~/CEdev/bin`)
<br />instructions on how to do that on: **[linux](http://unix.stackexchange.com/a/117470), [mac](http://stackoverflow.com/a/7502061/378298)**

An example command line, to put in your shell startup script for instance, may look like this:

    export CEDEV=~/CEdev && export PATH=~/CEdev/bin:$PATH

You are then ready to build your first program! [Click here](https://github.com/CE-Programming/toolchain/wiki/Building-your-first-program) to get started.


_(Note: unless you know exactly what you're doing, if you have already defined/overridden the `CFLAGS` or `LDFLAGS` env var in your shell, you may want to unset those for `make`)_