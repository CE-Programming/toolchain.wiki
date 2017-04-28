Because programs can tend to be quite large from a variety of factors such as images, bloated code, or other issues, the toolchain offers the ability to compress programs into a self extracting archive. This does not change the execution size, but rather the storage size which can be quite useful.

#### Configuration

Open the project's makefile and change the line:

    COMPRESSED ?= NO

To

    COMPRESSED ?= YES

And then rerun make. Depending on the entropy of your program, it may result in a smaller binary.