# Getting started

[Back to README](../README.md)

## Requirements

- Windows and Visual Studio 2022 with the **Desktop development with C++** workload, MSVC v143 and a Windows SDK.
- Git and a network connection.
- [vcpkg](https://github.com/microsoft/vcpkg) for raylib dependencies.

The project uses raylib and raymath for rendering and vector operations. C++17 is configured for x64.

## Build and run

### Set up vcpkg

If vcpkg is already installed and available on PATH, run `vcpkg integrate install` once if needed. Otherwise, in PowerShell, choose a directory outside the project and run:

```powershell
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg.exe integrate install
$env:Path = "$PWD;$env:Path"
```

The PATH assignment applies to this PowerShell session. You only need to enable Visual Studio's user-wide integration once per vcpkg installation.

### Restore dependencies

Open the project's root directory in the same PowerShell session. Create a local project manifest and add the dependency. Run the command to create the manifest only once.

```powershell
vcpkg new --application
vcpkg add port raylib
```

### Build in Visual Studio

1. Open [Brownian-Motion.sln](../Brownian-Motion.sln).
2. Select **Debug | x64** or **Release | x64**.
3. Open the C++ project's properties. Select **All Configurations** and **x64**. Then, under **vcpkg**, set **Use Vcpkg Manifest** to **Yes** and the triplet to `x64-windows`. Keep automatic linking enabled.
4. Build with **Ctrl+Shift+B** and run with **F5**.

Visual Studio uses vcpkg to restore, include and link the package and copy required runtime DLLs. See [Microsoft's MSBuild integration guide](https://learn.microsoft.com/en-us/vcpkg/users/buildsystems/msbuild-integration/) for details.

## First run

An 800 × 800 window displays 500 moving circles and an FPS counter. Four circles are larger and colored. Press **Esc** or close the window to exit.

The x64 Release executable is built under `build/x64/Release/Bin/`.


## Troubleshooting

| Problem | Check |
| --- | --- |
| Dependency headers cannot be found | Verify vcpkg integration, manifest mode and the x64 triplet. |
| Library or runtime errors | Check the vcpkg build output and ensure automatic linking and app-local DLL deployment are enabled. |
| Compiler or API errors | Verify the toolset and installed raylib version. |

Continue with the [architecture guide](project-structure.md).