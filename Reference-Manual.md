# Reference Manual

Here you can find detailed explanations for each functionality this project offers.

## Table of Contents

* [CompilerStandards](#compilerstandards)
  * [set_c_standard](#set_c_standard)
  * [set_cxx_standard](#set_cxx_standard)  
* [Executable](#executable)
  * [generate_executable](#generate_executable) 
* [Installation](#installation)
  * [install_executable](#install_executable)
  * [install_library](#install_library)
  * [install_data](#install_data)
* [Library](#library)
  * [generate_library](#generate_library)
* [Tests](#tests)
  * [generate_build_tests](#generate_build_tests)
  * [generate_test](#generate_test)

## CompilerStandards

### set_c_standard

Arguments:

* Standard (Optional, defaults to 11): C standard to use.

Sets C standard for caller's scope.

### set_cxx_standard

Arguments:

* Standard (Optional, defaults to 17): C++ standard to use.

Sets C++ standard for caller's scope.

## Executable

### generate_executable

Arguments:

* Executable name: Name of the executable.
* Source subdirectory (Optional, defaults to `/`): Subdirectory of `src` to search for source code.

Discover sources from `src` or `src/<Source subdirectory>` if passed and create an executable target named `Executable name`.

## Installation

This module handles GNUInstallDirs automatically, you do not need to include it.

### install_executable

Arguments:

* Target: name of the executable target to install, it will be in the `RUNTIME` directory (`bin`.)

Mark an executable for installation.

### install_library

Arguments:

* Target: name of the library target to install, it will be in the `LIBRARY` directory (`lib`.)

Mark a library for installation. Associated headers and the namelink component will also be installed.

### install_data

Arguments:

* Directory: name of the directory to install, it will be in the `DATA` directory (`share`.)

Mark a directory for installation.

## Library

### generate_library

Arguments:

* Library name: Name of the library
* Source subdirectory (Optional, defaults to `/`.): Subdirectory of `lib` to search for source code.
* Include subdirectiory (Optional, defaults to `/`): Subdirectory of `include` to search for public headers.
* No static library (Optional, defaults to false): Do not compile a static library.
* SO version (Optional, defaults to project's version major): SO version of the library

Discover sources from `lib/` or `lib/<Source subdirectory>` if passed and create a library target named `Library name`. If `Include subdirectiory` is not defined, but `Source subdirectory` is defined, it will default to that. If `No static library` is **not** passed, generates a static library target named `<Library name>_static.`


## Tests

This module automatically includes `CTest`.

### generate_build_tests

Generates the `build_tests` target, it must be called before any `generate_test` commands. Accepts no arguments.

### generate_test

Arguments:

* Source: Name of the source
* Library name (Optional): if passed, the final result will be linked with it.


Creates a test target named basename of the source file with a `_test` suffix and a binary named basename of the source file with a suffix of `_test_binary`.
