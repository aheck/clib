# CLib

CLib is a header-only library for C99 that implements the most important classes
from GLib: **GArray**, **GHashTable**, **GList** and **GString**.

GLib is a great library that provides some classes that are so useful that you
want to use them in every C project. For some of them you might even wish they
were part of the C standard libraray.

Unfortunately, GLib is a bit too heavy for many projects. An additional problem
that prevents its wide-spread use is its license: Many people don't want to use
LGPL licensed code or want to link everything statically which is in many cases
prevented by the LGPL.

Therefore CLib implements the APIs of the most important classes as header-only
libs under the MIT license.

## Usage

Pick the header files of the classes you want to use from *src/*, copy them to
a location in your project where header files are found by the compiler, and
include them in your C project files.

When you include a class for the first time in a compilation unit you need to
define *_CLIB_IMPL* to tell the preprocessor that you want the declarations
AND the implementations of the functions:

```c
#define _CLIB_IMPL 1
#include <gstring.h>
```

Whenever you use the same library again in the same compilation unit you only
need to include the header file:

```c
#include <gstring.h>
```

## Documentation

Since clib aims to be as API compatible as possible with GLib it is best to look
up the respective class in the GLib documentation:

[GArray](https://libsoup.org/glib/glib-Arrays.html)

[GHashTable](https://libsoup.org/glib/glib-Hash-Tables.html)

[GList](https://libsoup.org/glib/glib-Doubly-Linked-Lists.html)

[GString](https://libsoup.org/glib/glib-Strings.html)

Most methods are implemented. Missing methods and different behaviour are
considered bugs.

Pull requests are welcome!

## Out of Memory Errors

This library handles out of memory errors by printing an error message to
*stderr* and terminating the program via a call to *exit(1)*. This behaviour is
controversial and depending on your use case it might prevent you from using
clib. Unfortunately, this is how GLib handles out of memory errors and since
a goal of this lib is to be compatible with GLib we have to handle it the same
way.

For most use cases (like the ones for which people use GLib) this shouldn't be a
big problem, though.

## Building the Tests

Since this library is header-only the only purpose of the build system is to
build the tests.

Install Conan 2 and CMake 3.20 or newer (for the CTest commands below). Create a Conan profile once (skip
profile detection if you already have a configured default profile):

```bash
python -m pip install "conan>=2,<3"
conan profile detect
```

Start with a fresh build directory when migrating from Conan 1; old generated
files and CMake caches are not compatible with the new toolchain.

Run these commands from the project root on Linux and macOS:

```bash
conan install . --output-folder=build/debug -s build_type=Debug --build=missing
cmake -S . -B build/debug -G "Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Debug
cmake --build build/debug
ctest --test-dir build/debug --output-on-failure
```

On Windows with Visual Studio 2022:

```bash
conan install . --output-folder=build/debug -s build_type=Debug --build=missing
cmake -S . -B build/debug -G "Visual Studio 17 2022" "-DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake"
cmake --build build/debug --config Debug
ctest --test-dir build/debug -C Debug --output-on-failure
```

For a Release build, use `build/release` instead of `build/debug`, and replace
`Debug` with `Release` in the Conan, CMake and CTest commands above. Conan's
build type must match the configuration being built.

The following build types are supported (only on UNIX):

|Name | Description |
|---|---|
| Debug | Build with debug info but without a sanitizer |
| Release | Build with full optimization and without debug support |
| asan | Build with debug and address sanitizer |
| lsan | Build with debug and leak sanitizer |
| msan | Build with debug and memory sanitizer |
| ubsan | Build with debug and undefined behaviour sanitizer |

For most development purposes it is best to create an address sanitizer build:

```bash
conan install . --output-folder=build/asan -s build_type=Debug --build=missing
cmake -S . -B build/asan -G "Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake -DCMAKE_BUILD_TYPE=asan
cmake --build build/asan
ctest --test-dir build/asan --output-on-failure
```

Sanitizer configurations map to Conan Debug dependencies. Use `build_type=Debug`
when installing dependencies for `asan`, `lsan`, `msan` or `ubsan`; the sanitizer
flags apply to the project tests, not to the prebuilt dependencies.

### Asan on Windows

MSVC supports only Asan at the moment. After configuring the Windows Debug
build above, use:

```bash
cmake --build build/debug --config Asan
ctest --test-dir build/debug -C Asan --output-on-failure
```
