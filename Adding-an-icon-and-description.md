Your C programs can be built with an icon and description which will be displayed in compatible shells such as [Cesium](https://github.com/MateoConLechuga/Cesium/releases/latest) and [DoorsCE](http://dcs.cemetech.net/index.php/Main_Page). Here's how it works:

# Editing the makefile

In your project directory, open the file named `makefile`. Inside you will find these lines:

    #----------------------------
    ICONPNG := iconc.png
    DESCRIPTION ?= "xxx"
    #----------------------------

You can simply change the DESCRIPTION  string to change the description for your program (Please keep it under 25 characters)

To add an icon, place a 16x16 png formatted image in the same directory as the makefile with the name of whatever the ICONPNG is defined as, in this case `iconc.png`.

Save and exit the makefile and rebuild, and the icon and description will be automatically added to your program.