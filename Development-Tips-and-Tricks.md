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




