### CMake 3.7 or higher is required.  You are running version 2.8.12.2
* install the new version ([ref](https://askubuntu.com/questions/610291/how-to-install-cmake-3-2-on-ubuntu-14-04))
* try: 
`$ sudo apt-get install software-properties-common`

`$ sudo add-apt-repository ppa:george-edison55/cmake-3.x`

`$ sudo apt-get update`

AND

if  cmake is not installed:

`$ sudo apt-get install cmake`

if cmake is installed:

`$ sudo apt-get upgrade`

### __CMake can not determine linker language for target__
* Make sure you are adding the correct executables
* ex/

`set(SOURCE_FILES control_avatar.cpp)`

`add_executable(avatar ${SOURCE_FILES})`

### __invalid types ‘int[unsigned int]’ for array subscript__ (unresolved)
* [Vector ref](http://www.cplusplus.com/reference/vector/vector/operator[]/)

### __template argument 1 is invalid, vectors__

* std::vector requires elements to be [Copy Assignable](http://en.cppreference.com/w/cpp/concept/CopyAssignable), [ref]()
* make sure the type stored in the vector is a valid type (using the correct namespace and all)
* ex// `std::vector<dlib::rectangle> faces = detector(cimg);`
instead of
`std::vector<rectangle> faces = detector(cimg);`


## References
* [Cmake documentation](https://cmake.org/cmake/help/v2.8.11/cmake.html#command%3aadd_library)