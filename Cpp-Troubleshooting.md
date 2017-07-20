### CMake 3.7 or higher is required.  You are running version 2.8.12.2 (unresolved)
* install the new version
* try: ([ref](https://askubuntu.com/questions/610291/how-to-install-cmake-3-2-on-ubuntu-14-04))
`$ sudo apt-get install software-properties-common`

`$ sudo add-apt-repository ppa:george-edison55/cmake-3.x`

`$ sudo apt-get update`

AND

if  cmake is not installed:

`$ sudo apt-get install cmake`

if cmake is installed:

`$ sudo apt-get upgrade`

* try: ([ref](https://askubuntu.com/questions/829310/how-to-upgrade-cmake-in-ubuntu))
1. uninstall cmake: `$ sudo apt remove cmake`
2. [download](https://cmake.org/download/) latest binaries (latest version of cmake, as of 7/19 cmake-3.9.0-Linux-x86_64.sh)
3. make binary executable: run `chmod +x /path/to/cmake-3.9.0-Linux-x86_64.sh` (use your own file location instad of /path/to)
4. run `sudo /path/to/cmake-3.9.0-Linux-x86_64.sh`
5. script installs to `/opt/cmake-3.9.0-Linux-x86_64.sh` so make a symbolic link to get the `cmake` command: `sudo ln -s /opt/cmake-3.9.0-Linux-x86_64.sh* /usr/local/bin` 

* Try:
`sudo apt-get install build-essential`

`wget http://www.cmake.org/files/v3.2/cmake-3.2.2.tar.gz`

`tar xf cmake-3.2.2.tar.gz`

`cd cmake-3.2.2`

`./configure`

`make`
install with checkinstall

`sudo apt-get install checkinstall`

`sudo checkinstall`

* Try: 

1. Uninstall your current version.

`sudo apt-get purge cmake`

2. Go to official CMake webpage then download and extract the latest version.

`mkdir ~/temp`

`cd ~/temp`

`wget https://cmake.org/files/v3.9/cmake-3.9.0-rc5.tar.gz`

`tar xzvf cmake-3.9.0-rc5.tar.gz`

`cd cmake-3.9.0-rc5/`

3. Install it by running:
`./bootstrap`

`make -j4`

`sudo make install`

4. Test your new cmake version.

`cmake --version`

Results of cmake --version:

`cmake version 3.9.X`

`CMake suite maintained and supported by Kitware (kitware.com/cmake).`

* still not working...([ref](https://unix.stackexchange.com/questions/284848/cmake-not-found-yet-it-is-installed))
* Run: `PATH="$PATH:/home/usr/opt/bin"`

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

__this page is under construction__
__last edited by Sophia Nielsen 7/20/2017__