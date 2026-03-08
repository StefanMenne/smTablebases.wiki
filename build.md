# Build

---

# Build on Windows

A batch file is provided that can produce the following build variants:

| Output Folder | Description |
|---|---|
| `final` | Windows standalone executable |
| `final_linux` | Linux standalone executable |
| `release` | Platform-independent release build — requires .NET and Avalonia to be installed manually, but runs on Windows, Linux, and macOS |
| `debug` | Platform-independent debug build |

## Prerequisites

- Windows 10 or 11
- .NET 10
- Internet connection (MSBuild will automatically download all required NuGet packages, currently only the Avalonia packages)

## Commented-Out Build Options

The following options are available in the build file but are currently commented out:

| Option | Notes |
|---|---|
| AOT Windows standalone | AOT only speeds up startup time and brings no advantage for long-running .NET applications. It also prevents processor-specific code optimizations — tests confirm it runs slower. |
| macOS (x86) binaries | Not tested |
| macOS (ARM) binaries | Not tested |

## Linux AOT Build

A separate `build_linux_aot.bat` is provided for building a Linux AOT variant using Docker.

**Additional prerequisite:** Docker Desktop must be installed and running.

---

# Build on Linux

Building on Linux should be straightforward by converting the Windows batch file to a shell script. An AI assistant can handle this conversion and will also list the packages needed to install .NET and Avalonia on your Linux distribution.


