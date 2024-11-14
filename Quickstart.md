# Quickstart

To get started with cmake_utils. All you need is to copy the files into a sub-directory in your project. This can be as a git sub-module (the easiest way) or you can manually copy the files you need.

## Table of Contents

* [Using Git Sub-modules (recommended)](#using-git-sub-modules-recommended)
* [Copying Manually](#copying-manually)
* [Project Structure](#project-structure)
* [Example (Library)](#example-library)
* [Example (Executable)](#example-executable)


## Using Git Sub-modules (recommended)

Easiest way to use cmake_utils is to use it as a git sub-module. In your project root, run the following command (Yes I know we all love one-liner installation instructions):

```sh
git submodule add --name cmake https://github.com/GlobularOne/cmake_utils.git cmake
```

You can now use cmake_utils with including it's utilities from the `cmake` directory. You can change the last argument to change where it would end up being if you are using the name `cmake` for some other file or directory.

## Copying Manually

Each cmake file in this project is completely self-standing, you can copy the file and put it somewhere then include it. We would appreciate it if you copy the license file or let the user know you are using this project (we don't force a print statement for this into your build files, and never will.)

## Project Structure

Cmake_utils uses a fairly standard project structure:

* `src`: Source code for executables and any private header you might use for them.
* `lib`: Source code for libraries and any private header you might use for them.
* `tests`: Source code for tests and any private header you might use for them.

## Example (Library)

First let's look at the directory structure of our example:

```
|-- cmake
|   |-- ...
|-- include
|   |-- mylib.h
|-- lib
|   |-- utils.c
|   |-- priv.h
|-- tests
|   |-- generate.c
|-- CMakeLists.txt
...
```

We have cmake_utils in `cmake` (you can put it anywhere you want). a public header in `include` for our library. Source code and private header in `src` (other layouts are supported, for that see documentation for `Library` or `Executable`) and test cases in `tests`. Lastly we have a `CMakeLists.txt` that we will include below:

```cmake
cmake_minimum_required(VERSION 3.9)
project(
  mylib
  VERSION "1.0.0"
  DESCRIPTION "My extremely fantastic library"
  HOMEPAGE_URL "https://example.com/extremely_fantastic"
  LANGUAGES C)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Import functionality we need, here we use CompilerStandards, Library, Tests, Installation
include(cmake/CompilerStandards.cmake)
include(cmake/Library.cmake)
include(cmake/Tests.cmake)
include(cmake/Installation.cmake)

set_c_standard()

include_directories(include)

generate_library(mylib)

generate_build_tests()

generate_test(test.c mylib_static)

install_library(mylib)

include(CPack)
```

You can see a lot would be happening, here is an explanation of what is happening:

```cmake
cmake_minimum_required(VERSION 3.9)
project(
  mylib
  VERSION "1.0.0"
  DESCRIPTION "My extremely fantastic library"
  HOMEPAGE_URL "https://example.com/extremely_fantastic"
  LANGUAGES C)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

These are fairly descriptive and standard to cmake.

```cmake
include(cmake/CompilerStandards.cmake)
include(cmake/Library.cmake)
include(cmake/Tests.cmake)
include(cmake/Installation.cmake)
```

We are including functionality we will be using.

```cmake
set_c_standard()
```

Cmake_utils function to set C standard, by default C11. You can pass a C standard to it instead (`set_c_standard(99)`), for C++ use `set_cxx_standard`.

```cmake
include_directories(include)
```

Standard cmake for ensuring public headers can be included as well.

```cmake
generate_library(mylib)
```

Generates a shared library from automatically discovered sources. It does a list of things:

* Find library-specific public include directories and ensure it can be used.
* Automatically find out SO version.
* Discover source code files for the library.
* Generate a shared library with the passed name, and a static library with a `_static` suffix (e.g `mylib_static`.)
* Assign public headers of that library to that library so installation can install them as well.

```cmake
generate_build_tests()
```

Generates a target named `build_tests` which is a a phony target that will automatically cause all tests to be built.

```cmake
generate_test(generate.c mylib_static)
```

Generates a test case:

* Creates a test target named basename of the source file with a `_test` suffix (e.g `generate_test`.)
* Creates a binary named basename of the source file with a suffix of `_test_binary` (e.g `generate_test_binary`.)
* You can optionally pass a library name to it to link to, here it uses the static library built with `generate_library`.

```cmake
install_library(mylib)
```

Marks `mylib` to be installed, the library itself, the public headers associated with it and it's namelink component will be installed.

```cmake
include(CPack)
```

Standard cmake module `CPack` for packing the results if need be.

## Example (Executable)

Cmake_utils doesn't only support building and installing libraries! It can generate executables as well! This time we will use this project structure:

```
|-- cmake
|   |-- ...
|-- include
|   |-- mylib.h
|-- lib
|   |-- utils.c
|   |-- priv.h
|-- src
|   |-- main.cpp
|-- tests
|   |-- generate.c
|-- CMakeLists.txt
...
```

All we added is a source file in `src` (which is for executables, remember?) that is written in C++. Here is the content of CMakeLists.txt:

```cmake
cmake_minimum_required(VERSION 3.9)
project(
  mylib
  VERSION "1.0.0"
  DESCRIPTION "My extremely fantastic library"
  HOMEPAGE_URL "https://example.com/extremely_fantastic"
  LANGUAGES C CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Import functionality we need, here we use CompilerStandards, Library, Executable, Tests, Installation
include(cmake/CompilerStandards.cmake)
include(cmake/Library.cmake)
include(cmake/Executable.cmake)
include(cmake/Tests.cmake)
include(cmake/Installation.cmake)

set_c_standard()
set_cxx_standard()

include_directories(include)

generate_library(mylib)

generate_executable(myexec)

generate_build_tests()

generate_test(test.c mylib_static)

install_library(mylib)

install_executable(myexec)

include(CPack)
```
