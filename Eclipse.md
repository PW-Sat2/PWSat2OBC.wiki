## Importing project

1. Download Eclipse C++ (http://www.eclipse.org/downloads/)
1. Create `build` folder as sibling to source folder
1. Go to `build` folder
1. Run `cmake -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_ECLIPSE_GENERATE_SOURCE_PROJECT=TRUE <path to source folder>`(use `Eclipse CDT4 - MinGW Makefiles` on Windows)
1. In Eclipse, select __Import...__, 
1. Select __General -> Existing project into workspace__, click __Next__
1. Select root directory: build folder
1. In Projects select __PWSat2__
1. Click __Finish__

Now project is imported into Eclipse. Make targets are available in 'Make targets' view. 'Build project' action invokes `make all`. Source files are visible under [Source Directory] in Project Explorer.


## Code Completion does not work

1. Close project in Eclipse
1. Open `.cproject` file in text editor
1. Find line similar to `<pathentry kind="mac" name="__cplusplus" path="" value="199711L"/>` and delete it
1. Save `.cproject`
1. Open project in Eclipse
1. Select __Project -> C/C++ Index -> Rebuild__

## GDB Hardware Debuggging
__TODO__

## GTest runner
__TODO__