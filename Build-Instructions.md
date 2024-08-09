This document provides information on how to build and execute the Quarter examples:

* HelloCone - A simple SoWin ExaminerViewer displaying a cone

# HelloCone Example

To build the HelloCone example, use the QtCreator "_coin3d-examples.pro_" project. Select **Build Project "coin3d-examples"** from the **Build** menu.

## HelloCone Runtime Execution

### Linux Configuration

To run the HelloCone example, configure the Projects->Run->Environment (in QtCreator) to reference the correct "**LD_LIBRARY_PATH**". Add "**/usr/local/lib**" to the path.

Press the green forward arrow. You should see a yellow cone in the Quarter Qt window.