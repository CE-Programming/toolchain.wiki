The CE C toolchain requires the editing of two environment variables; one at the user level and one at the system level.

Here are the below steps to manually add the environment variables, if setting up under linux or macOS, or if the windows setup tool does not work.

1. Add a user environment variable named `CEDEV`, pointing to the CEdev folder, i.e. (`C:\CEdev`) _(instructions on how to do that on: [Windows](http://www.computerhope.com/issues/ch000549.htm), [Mac](http://stackoverflow.com/a/7502061/378298), [Linux](http://unix.stackexchange.com/a/117470))_
2. Edit the system environment variable called `PATH` and _append_ the `bin` folder in the CEdev folder i.e. (`C:\CEdev\bin`) _(instructions on how to do that on: [Windows](http://www.computerhope.com/issues/ch000549.htm), [Mac](http://stackoverflow.com/a/7502061/378298), [Linux](http://unix.stackexchange.com/a/117470))_
3. If you are running under Linux or macOS, [wine](https://www.winehq.org/) is required to build your projects. Usually using the absolute path to make.exe in the CEdev/bin directory works the best, i.e. `wine ~/CEdev/make.exe`