# Overview
# References
- [Sample code](http://dlib.net/face_landmark_detection_ex.cpp.html)
- [Landmark positions reference](http://www.pyimagesearch.com/2017/04/10/detect-eyes-nose-lips-jaw-dlib-opencv-python/)
# Trouble Shooting
## Including dlib in your Clion project 
1. Add to CMakeLists.txt:
`find_package(dlib REQUIRED)`
`include_directories(${dlib INCLUDE DIRS})`
`set(LIBS ${LIBS} ${dlib_LIBRARIES})`
`target_link_libraries(${PROJECT_NAME} ${dlib_LIBS})`
2. Add FindDlib.cmake to ...
3.

_Error_
[try and catch](https://stackoverflow.com/questions/6755991/catching-stdexception-by-reference)

__References__
* [How to find libraries](https://cmake.org/Wiki/CMake:How_To_Find_Libraries)
* [Example find dlib cmake file](https://github.com/SyllogismRXS/opencv-workbench/blob/master/cmake/Modules/FindDLIB.cmake)
* [Examble dlib config cmake file](https://github.com/davisking/dlib/blob/master/dlib/cmake_utils/dlibConfig.cmake.in)

_last edited by Sophia Nielsen on 6/27/17_
