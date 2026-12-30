# Project Name
VTK-Render-Large-Assembly-Optimized
## Project Discription
A lightweight C++ demo showcasing how to eliminate rendering bottlenecks in VTK when visualizing a large number of 3D objects by merging multiple geometries into a single rendering pipeline.
## Problem Statement
In standard VTK applications, creating a separate `vtkActor` (and mapper) for each individual object introduces significant CPU-to-GPU overhead and excessive **draw calls**. When the number of objects scales up, this often leads to severe frame rate drops.
## My Environment
* VTK 9.6.2
* CMake 4.5.1
* Windows SDK 10.26
* CPU: Intel(R) Core(TM) i5-1035G4 CPU @ 1.10GHz
* GPU: Intel(R) Iris(R) Plus Graphics (128M)

## Build Instructions
```bash
mkdir build
cd build
cmake ..
cmake --build . --config Release
```
