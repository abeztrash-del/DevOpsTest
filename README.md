# DevOpsTest

A minimal C++17 "Hello, World!" application built with CMake.

## Prerequisites

- [CMake](https://cmake.org/download/) 3.15 or newer
- A C++17-capable compiler, for example:
  - Windows: Visual Studio 2022 or newer (MSVC) with the "Desktop development with C++" workload
  - Linux/macOS: GCC 7+ or Clang 5+

## Project structure

```
.
├── CMakeLists.txt   # Build configuration (target: hello)
└── src/
    └── main.cpp     # Application source
```

## Build

From the repository root:

```powershell
# Configure (generates build files into the "build" directory)
cmake -S . -B build

# Compile
cmake --build build --config Release
```

`--config` is required for multi-config generators such as Visual Studio. On single-config generators (Makefiles, Ninja) set the build type at configure time instead:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## Run

Windows (Visual Studio generator):

```powershell
.\build\Release\hello.exe
```

Linux/macOS (or other single-config generators):

```bash
./build/hello
```

Expected output:

```
Hello World !!!!!
```

## Clean

Delete the `build` directory to remove all generated files:

```powershell
Remove-Item -Recurse -Force build
```
