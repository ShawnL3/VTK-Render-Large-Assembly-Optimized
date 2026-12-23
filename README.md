# Project Name
VTK-Render-Large-Assembly-Optimized
## Project Discription
A lightweight C++ demo showcasing how to eliminate rendering bottlenecks in VTK when visualizing a large number of 3D objects by merging multiple geometries into a single rendering pipeline.
## Problem Statement
In standard VTK applications, creating a separate `vtkActor` (and mapper) for each individual object introduces significant CPU-to-GPU overhead and excessive **draw calls**. When the number of objects scales up, this often leads to severe frame rate drops and UI stuttering during interactive rotation or zooming.
## Prerequisites
Before building this project, ensure you have the following installed on your machine:
* **CMake 3.12+
* **C++ Compiler** supporting C++11
* **VTK** 7.0+ installed

## Build Instructions
mkdir build
cd build
cmake .. -DVTK_DIR=/path/to/VTK   # 如果 VTK 已在系统默认路径，可省略 -DVTK_DIR
cmake --build . --config Release
