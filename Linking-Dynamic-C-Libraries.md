The dynamic C libraries such as GraphX, KeypadC, and FileIOC require a simple step in order to avoid linking errors such as the following:

    WARNING --> Symbol _kb_Scan (obj\main.obj) is not defined.

To fix this; open the `makefile` in your project directory and follow the directions when you see the section listed below:

    #Add shared library names to the L varible, for instance:
    # L := graphx fileioc keypadc
    L := 
