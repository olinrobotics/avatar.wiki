###__CMake can not determine linker language for target__
* Make sure you are adding the correct executables
* ex/

`set(SOURCE_FILES`
        `control_avatar.cpp)`

`add_executable(avatar ${SOURCE_FILES})`

## References
* [Cmake documentation](https://cmake.org/cmake/help/v2.8.11/cmake.html#command%3aadd_library)