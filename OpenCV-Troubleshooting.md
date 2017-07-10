### Undefined reference to `cv::VideoCapture::VideoCapture(int)' 
* Video capture moved to videoio ([ref](https://stackoverflow.com/questions/25876684/opencv-3-0-undefined-reference-error))
* [include videoio](http://docs.opencv.org/3.1.0/d8/d8e/videoio_2videoio_8hpp.html): try adding `include <opencv2/videoio.hpp>`
* linking error ([ref](https://stackoverflow.com/questions/20450035/undefined-reference-to-when-using-library-in-c), [ref](https://github.com/facebook/C3D/issues/253))
* __Solution__: link openCV in Cmake, ([documentation](https://cmake.org/cmake/help/v3.0/command/target_link_libraries.html),
 [stack overflow](https://stackoverflow.com/questions/22598208/linking-opencv-libraries-included-as-an-external-project-via-cmake))
* ex/ 

`set(OpenCV_DIR "/usr/lib/opencv")`

`find_package(OpenCV REQUIRED COMPONENTS core imgproc highgui)`

`include_directories(${OpenCV_INCLUDE_DIRS})`

`target_link_libraries(${PROJECT_NAME} ${OpenCV_LIBS})`

_Last edited by Sophia Nielsen 7/10/2017_