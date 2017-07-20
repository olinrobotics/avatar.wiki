### bash: /opt/ros/indigo/setup.bash: No such file or directory

* wrong file path

### catkin_make: command not found (unresolved)

* Try: sourcing setup file ([ref](http://answers.ros.org/question/212492/catkin_make-command-not-found/))

`source /opt/ros/indigo/setup.bash`

* Workaround: # 
`In a CMake project`

`$ mkdir build`

`$ cd build`

`$ cmake ..`

`$ make`

`$ make install  # (optionally)`

(found that CMake was not installed `sudo apt-get cmake`)


* Try: correct file path

`source /devel/setup.bash`

### CMake Error: CMAKE_MODULE_PATH does not contain Findcatkin.cmake

* Try: Reinstalling ros
`$ sudo apt-get ros-indigo-catkin`


### The manifest (with format version 2) must not contain the following tags: run_depend
(when running catkin_make)
* This is an error in the package.xml
* Try: not specifying package format so tag is just `<package></package>`
### Package version "0.1" does not follow version conventions
(When running catkin_make)
* An error in package.xml
* The version number convention is as follows: MAJOR.MINOR.PATCH

## Reference
* [Specification of package manifest format (package.xml)](http://www.ros.org/reps/rep-0127.html#version)
