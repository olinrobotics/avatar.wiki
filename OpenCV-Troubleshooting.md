### Undefined reference to `cv::VideoCapture::VideoCapture(int)' (unresolved)
* Video capture moved to videoio ([ref](https://stackoverflow.com/questions/25876684/opencv-3-0-undefined-reference-error))
* [include videoio](http://docs.opencv.org/3.1.0/d8/d8e/videoio_2videoio_8hpp.html): try adding `include <opencv2/videoio.hpp>`
* linking error ([ref](https://stackoverflow.com/questions/20450035/undefined-reference-to-when-using-library-in-c), [ref](https://github.com/facebook/C3D/issues/253))
* link to openCV (Haaaalp)

_Last edited by Sophia Nielsen 7/10/2017_