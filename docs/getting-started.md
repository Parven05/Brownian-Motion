# Getting started

[Back to README](../README.md)

## Requirements

- Windows with Visual Studio 2022 and the Desktop development with C++ workload.
- The MSVC v143 toolset and Windows SDK.
- An x64 raylib library compatible with MSVC and its headers, including `raylib.h` and `raymath.h`.

The supplied Visual Studio project uses C++17 in its x64 configurations. Raylib is an external dependency and must be configured separately.

## Build and run

Clone the repository and open the solution.

```sh
git clone https://github.com/Parven05/Brownian-Motion.git
cd Brownian-Motion
```

1. Open `Brownian-Motion.sln` in Visual Studio.
2. Select `Release` and `x64` in the toolbar.
3. Right-click the project in Solution Explorer and open **Properties**.
4. Under **C/C++ > General > Additional Include Directories**, retain the existing entries and add the directory containing `raylib.h` and `raymath.h`.
5. Under **Linker > General > Additional Library Directories**, add the directory containing the raylib `.lib` file.
6. Under **Linker > Input > Additional Dependencies**, retain the existing entries and add the raylib library and its Windows dependencies. For a static MSVC raylib build, these typically include `raylib.lib`, `opengl32.lib`, `gdi32.lib`, `winmm.lib`, `user32.lib`, and `shell32.lib`. Use the library filename and runtime settings appropriate to your raylib build.
7. Build with `Ctrl+Shift+B` and run with `Ctrl+F5`.

For a shared raylib build, use its import library and place the matching DLL beside the executable. Repeat the configuration for `Debug | x64` if you want to debug the program.

Raylib downloads and additional setup information are available from the [raylib repository](https://github.com/raysan5/raylib).

## What to expect

An 800 × 800 window opens with 500 moving circles and an FPS counter in the top-left corner. Four circles are larger and colored. The remaining circles are white. Press `Esc` or close the window to exit.

The x64 Release executable is built under `build/x64/Release/Bin/`.

## Troubleshooting

| Problem | Check |
| --- | --- |
| `raylib.h` or `raymath.h` cannot be found | Check the raylib include directory. |
| `LNK1104` when opening a library | Check the library filename and directory. |
| Unresolved external symbols (`LNK2019`) | Check the raylib library and required Windows libraries in the linker settings. |
| Machine type conflict (`LNK1112`) | Ensure the raylib library and project both target x64. |
| A DLL is missing at launch | Copy the matching raylib DLL beside the executable if using a shared build. |

Read the [project structure](project-structure.md) to see how the source files work together.
