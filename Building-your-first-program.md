Assuming everything has installed correctly, this tutorial will show you how to build your first program.

From the toolchain installation folder on your disk, open the `examples` folder, and then locate and open the folder `hello_world`.

If you haven't already, open a command window. (If you are using windows and don't know how to do this, press shift in an empty part of the file explorer and right click. You will then see an option to `Open command window here` in the context menu)

Type `make` and press enter.

If your toolchain is correctly configured, you should see something similar to the image below, and the program (named DEMO.8xp) will be located in the `bin` folder, which can then be sent to an emulator such as [CEmu](https://github.com/CE-Programming/CEmu), or a real calculator using [TI Connect CE](https://education.ti.com/en/us/products/computer_software/connectivity-software/ti-connect-ce-software/tabs/overview)

And that's about all there is too it! Of course, rather than using the command line, you can set up your [favorite IDE](https://www.qt.io/) to use the toolchain's custom makefile.

![](https://usercontent.irccloud-cdn.com/file/ftBtP61z/image.png)

The following briefly describes the folder structure and files present throughout the toolchain examples:

# Folders

`bin`: This is where the resultant program will be placed

`obj`: When compiling, object and source files are temporarily used here. In most cases, you will never have to open this.

`src`: This is the directory where all of your source files are

# Files

`iconc.png`: This is the 16x16 icon image that can be used in compatible shells such as [Cesium](https://github.com/MateoConLechuga/Cesium/releases)

`makefile`: This file is used by make to build your program. Inside are options for setting the program name, description, and more.

`readme.md`: This is simply a text file that explains what the demo is. Contents vary, but it is always a good idea to read.