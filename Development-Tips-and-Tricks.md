# Introduction 

A good portion of the Bock squad has been using [Visual Studio Code](https://code.visualstudio.com/) for development on the [grpc-device repo](https://github.com/ni/grpc-device).
 
Main advantages being 
- Lightweight
- Available on both Windows and Linux
- Suite of extensions that suited our needs
The rest of this Wiki page assumes the use of Visual Studio Code for IDE.

# Useful Extensions

The following are Visual Studio Code extensions that have proved useful for development on the grpc-device repo.
 
- C/C++
- C++ TestMate
- Code Spell Checker
- CMake Tools
- Mako
- Python
- vscode-proto3

# Clang-format On Save

Instead of having to remember to manually run clang-format to get your C++ updates in the proper form it's handy to set up clang-format to run when you save the C++ file you've been working on.

## Pre-requisites

- Visual Studio Code
- C/C++ Extension

## Setup
 
**[Recommended]: Edit Workspace settings, not User settings.**

![EditWorkspaceSettings](https://user-images.githubusercontent.com/77176215/181112615-c06315b9-34eb-49bd-a480-2b138a1947c0.PNG)
 
1. Edit the C/C++ extension settings as follows
    1. Navigate to the C/C++ extension settings
    1. Append "format" in the search bar
    1. Set "Clang_format_fallback Style" to "Google"
    1. Set "Clang_format_style" to "file"

    ![C++ExtensionSettings](https://user-images.githubusercontent.com/77176215/181112810-bd8490df-9396-4685-909b-06f4417db2ff.gif)

 
1. Edit the Text editor Formatting settings as follows
    1. Navigate to the Text Editor -> Formatting
    1. Check Editor: Format On Save
    1. Set "Format on Save Mode" to "file"
 
    ![FormatOnSaveSettings](https://user-images.githubusercontent.com/77176215/181112947-9142e6cd-4c83-42fb-aeb9-65ed7569a740.gif)

## Example
After configuring the settings mentioned above, when you save a C++ file it should apply the settings specified in the repo's root .clang-format file to the file under edit as follows:

![ExampleFormatOnSave](https://user-images.githubusercontent.com/77176215/181113153-b3472338-64d4-43a4-9086-4720a61a255b.gif)

# Setup Python Virtual Environment

For the best IDE experience, you need the following tools installed in the python virtual environment used by vscode:
- black
- mypy
- ni-python-styleguide

All of these can be installed via pip install , but they are also included in the virtual environment created cmake build. To use this virtual environment:
1. Build grpc-device at least once with cmake.
1. Ctrl+Shift+P to bring up the command palette.
1. Select Interpreter
1. Select the interpreter .\build\venv\Scripts\python.exe
1. Note that this setting is saved per-workspace in an internal vscode database.

![SetupPythonVirtualEnvironment](https://user-images.githubusercontent.com/77176215/181113596-9ac8d27f-3a61-478b-8134-5514dcec8398.PNG)

# Black Format on Save

Black formatting is enforced for python code and examples as part of the grpc-device github workflow build.
 
This can be run from the command line:

```console
pip install black
black source/codegen examples
```
 
For IDE configuration:
 
## Pre-requisites
- Setup virtual environment above
 
Note that black is included in the venv created by our build, so you can use that or `pip install` for a global installation.
 
## Setup
 
1. Navigate to Extensions -> Python
1. Change Formatting: Provider to black

    ![ChangeFormatToBlack](https://user-images.githubusercontent.com/77176215/181114154-9f0b1bb5-d400-4338-ab69-b34b84e4d3bf.PNG)

Black cannot format "modifications-only" so ensure that Format on Save is set to "file":
 
![FormatOnSaveSetToFile](https://user-images.githubusercontent.com/77176215/181114241-e5f73635-c5bd-4754-8884-0c11adfd0ab6.PNG)

# ni-python-style guide compatible flake8

ni-python-styleguide formatting is enforced for python code and examples as part of the grpc-device github workflow build.
 
This can be run from the command line:
 
```console
pip install ni-python-styleguide
ni-python-styleguide lint source/codegen/*.py examples
```
 
For IDE configuration:
 
## Pre-requisites
- Setup virtual environment above
 
## Setup
 
1. `Ctrl+,` to open settings.
1. Select `Workspace` settings.
1. Navigate to Extensions -> Python.
1. Select the checkbox for `Flake8 enabled`
1. Add the following entries to `Flake8 Args`:
    - `--config`
    - `build/venv/Lib/site-packages/ni_python_styleguide/config.ini`

    ![Flake8Args](https://user-images.githubusercontent.com/77176215/181114548-2a8a5d5b-0ede-4ad6-8d53-33fe5b994f7f.PNG)

# Mypy

Mypy is a useful tool for type-checking in python. It is run on examples as part of the `validate_examples.py` script. It can be used to catch type errors in development and encourage the use of helpful type hints.
 
It can be run from the command line:
```console
pip install mypy
mypy <directory> --check-untyped-defs
```
For IDE configuration:
 
## Pre-requisites
- Setup virtual environment above
 
## Setup
 
1. `Ctrl+`, to open settings.
1. Select `Workspace` settings.
1. Navigate to Extensions -> Python.
1. Select the `Mypy Enabled` checkbox.

    ![EnableMypy](https://user-images.githubusercontent.com/77176215/181114986-66fde18d-1061-489e-b8e2-c650466c7c18.PNG)

# Ninja

grpc-device builds a lot faster with [Ninja](https://ninja-build.org/) and it's easy to use with CMake.
 
Install Ninja with your package manager (chocolatey on Windows). On windows `nasm` is also required:

```console
choco install ninja
choco install nasm
```

## Command line

Depending on your terminal config, you may need to run `vcvarsall.bat` to setup `CMAKE_C_COMPILER` and `CMAKE_CXX_COMPILER`:

```console
call "%VS140COMNTOOLS%..\..\VC\vcvarsall.bat" x64
```
 
Just add -GNinja to your configure call. (Clean first)
```console
cmake .. -GNinja
```

See [gRPC docs](https://github.com/grpc/grpc/blob/master/BUILDING.md#windows-using-ninja-faster-build) for more details.

## VSCode extension
In the CMake Tools extension, set the Generator setting to "Ninja" (with no quotes). You will probably have to clean and rebuild after that.