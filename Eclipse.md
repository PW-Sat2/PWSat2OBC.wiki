## Importing project

1. Download Eclipse C++ (http://www.eclipse.org/downloads/)
1. Create `build` folder as sibling to source folder
1. Go to `build` folder
1. Run `cmake -G "Eclipse CDT4 - Unix Makefiles" <path to source folder>`(use `Eclipse CDT4 - MinGW Makefiles` on Windows)
1. In Eclipse, select __Import...__, 
1. Select __General -> Existing project into workspace__, click __Next__
1. Select root directory: build folder
1. In Projects select __PWSat2__
1. Click __Finish__

Now project is imported into Eclipse. Make targets are available in 'Make targets' view. 'Build project' action invokes `make all`. Source files are visible under [Source Directory] in Project Explorer.

## GDB Hardware Debuggging
1. Install `GNU ARM C/C++ JLink Debugging` from update site http://gnuarmeclipse.sourceforge.net/updates
1. Open __Debug Configurations__
1. Create new __GDB Segger JLink Debugging`
1. In __C/C++ Application__ select `build\<platform>\bin\pwsat` file
1. On __Debugger__ tab enter path to `JLinkGDBServerCL.exe` file
1. In __Device name__ enter `EFM32GG990F1024`
1. In __GDB Client Setup -> Executable__ enter path to `arm-none-eabi-gdb` from GCC toolchain

## Code completion and C++
Unfortunately CMake is not able to generate proper `.cproject` file and C++ indexer in Eclipse thinks that code is using C++98 standard. That decision in based on `__cplusplus` value put in `.cproject` by CMake. Changing that value to `201402L` will not work as project files are regenerated during build. Fortunately it is possible to instruct Eclipse to detect compiler settings (including `__cplusplus` by itself).

1. Go to *Window -> Preferences -> C/C++ -> Build -> Settings* and go to *Discovery* tab
1. Select *CDT GCC Built-in Compiler Settings Cross ARM [Shared]*
1. Edit *Command to get compiler specs* to match: `<toolchain path>\bin\arm-none-eabi-${COMMAND} ${FLAGS} ${cross_toolchain_flags} -E -P -v -dD "${INPUTS}"  -std=c++14`
1. Click *OK* 
1. Open project properties: *Project -> Properties -> C/C++ General -> Preprocessor Include Path, Macros etc*
1. Check *CDT GCC Built-in Compiler Settings Cross ARM [Shared]* entry and check *Use global provider shared between projects*
1. Move *CDT GCC Built-in Compiler Settings Cross ARM [Shared]* **above ***Contributed PathEntry Containers [Shared]* 
1. Close project properties by clicking *OK*

Solution based on StackOverflow answer: http://stackoverflow.com/a/24561615/995351
