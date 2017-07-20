### 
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
