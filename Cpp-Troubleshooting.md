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