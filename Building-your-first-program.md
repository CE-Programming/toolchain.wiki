# Building

This toolchain uses 'make' to compile your programs. We are going to compile the first demo program, a classic 'Hello World!'

Open a command window ([instructions](http://www.digitalcitizen.life/7-ways-launch-command-prompt-windows-7-windows-8)), and navigate to the `CEdev\examples\demo_0` folder.

If you are on Windows, simply type 'make' (without the quotes), and press enter.

If you are on linux or macOS, type 'wine *path-to-CEdev\bin\*make.exe', and press enter.

If your toolchain is correctly configured, you should see something similar to the image below, and a the demo (named DEMO0.8xp) will have bin placed in the `demo0 \bin` folder, which can then be sent to an emulator such as [CEmu](https://github.com/CE-Programming/CEmu), or a real calculator using [TI Connect CE](https://education.ti.com/en/us/products/computer_software/connectivity-software/ti-connect-ce-software/tabs/overview)

And that's about all there is too it! Of course, rather than using the command line, you can set up your [favorite IDE](https://www.qt.io/) to use the toolchain's custom makefile.

![](http://i.imgur.com/IQGAQzo.png)

The following briefly describes the folder structure and files present throughout the toolchain examples:

# Folders

`bin`: This is where the resultant program will be placed

`obj`: When compiling, object and source files are temporarily used here. In most cases, you will never have to open this.

`src`: This is the directory where all of your source files are

# Files

`iconc.png`: This is the 16x16 icon image that can be used in compatible shells such as [Cesium](https://github.com/MateoConLechuga/Cesium/releases)

`makefile`: This file is used by make to build your program. Inside are options for setting the program name, description, and more.

`readme.md`: This is simply a text file that explains what the demo is. Contents vary, but it is always a good idea to read.