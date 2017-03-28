This page provides instructions for building Stacks. First, an overview is provided. Then, each
build artifact is described in more detail.

## Overview

The general pattern to build Stacks is as follows:

1. Run CMake.
1. Build whichever target, or targets, you desire.

Only the first step, CMake, is required. All other steps are only necessary to build a particular
artifact. For example, if you don't plan to modify Stacks, you probably don't need to create the
developer reference manual.

The available build targets are:

| Target | Description |
|:---|:---|
| reference | This target builds a reference manual for the source code. This **not** a user manual for the software. |
| stacks | This target builds the Stacks application. |

## CMake

Stacks is designed to be cross-platform. As such, it uses [CMake](https://www.cmake.org) to generate
build files on various platforms. The minimum version required is 3.5.

Stacks does not allow in-source builds. This includes building in a dedicated directory within the
repository. Thus, you need to create a build directory outside the repository.

After creating your build directory, just `cd` to it and run CMake. The example below assumes the
Stacks repository is in the directory `stacks` in your home directory, and that you plan to build in
the directory `stacks-bin`, also in your home directory. Of course, you can use a different
directory structure.

```
$ mkdir ~/stacks-bin
$ cd ~/stacks-bin
$ cmake ~/stacks/
```

Stacks allows you to specify various build configuration parameters, either on the command line or
by using the CMake GUI. The options are listed below, but detailed in the sections to which they
pertain.

| CMake Variable | Description |
|:---|:---|
| CMAKE\_BUILD\_TYPE | Sets whether to build a release or debug version of the software. |
| plantuml\_jar\_hints | Tells CMake where it might find the plantuml JAR file. |

## Stacks Application

To build the Stacks application, build the `stacks` target.

###### Linux

```
$ make stacks
```

This builds the executable file `bin/stacks`.

The requirements for building Stacks are:

- A C++14 compliant compiler. I currently use GCC 6.2.0.
- The Qt5 development libraries. I currently use Qt 5.6.1.

##### CMake Options

| Option | Values | Description |
|:---|:---|:---|
| CMAKE\_BUILD\_TYPE | `release` or `debug` | This tells CMake whether to set up a release or debug build. CMake, in turn, sets appropriate compiler and linker options. This has no effect on generators which support dynamically selecting the build type, such as MS Visual Studio. |

## Stacks Developer Reference

The developer reference is a reference document of the source code. To build the documentation,
build the target `reference`.

###### Linux

```
$ make reference
```

The reference is in `reference/html`; open the file `index.html`. If you have pdflatex, a PDF version is created at
`reference/latex/refman.pdf`.

Here is a list of software needed to build the reference manual:

| Application | Required? | Notes |
|:---|:---:|:---|
| [Doxygen](http://www.stack.nl/~dimitri/doxygen/) | :white\_check\_mark: | Without this, you can't create the reference. If CMake cannot locate Doxygen, the `reference` build target will not be available. |
| [dot](http://www.graphviz.org/) | :x: | Dot, from GraphViz, is used to create various diagrams. You can create the reference manual without dot, but graphs will not be generated. |
| [PlantUML](http://plantuml.com/) | :x: | PlantUML is used to generate UML diagrams described in the code. Again, this isn't necessary, you just won't get the UML diagrams in the reference. |
| pdflatex | :x: | This is required if you want the PDF reference manual. If CMake cannot find it, only the HTML reference will be generated. |
| [make](https://www.gnu.org/software/make/) | :x: | This is also required to generate the PDF reference. Without, only the HTML reference will be created. |
