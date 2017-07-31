## [Making a ROS Package](ADD LINK)

1. Make sure you have a [workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace).
2. If you don't already have a directory:
* Create the catkin package
* `$ cd catkin_ws/src`
* `$ catkin_create_pkg <package_name> [depend1] [depend2] [depend3]`
3. If you have a directory (and you don't want to start from scratch), use the following steps to make it my hand.
4. Add a [package.xml](http://wiki.ros.org/catkin/package.xml)

__Required tags__
* package name
* version
* description
* maintainer
* liscence (liscence info [here](https://www.gnu.org/licenses/license-recommendations.html))
* dependencies

You can find a commented example [here](https://github.com/olinrobotics/edwin/blob/master/package.xml)

5. Include CMakeLists.txt that [includes catkin](http://wiki.ros.org/catkin/CMakeLists.txt)
* find_package
* add [message_files](http://wiki.ros.org/msg)
* add [service_files](http://wiki.ros.org/srv)
* add action_files ([is this the link?](http://wiki.ros.org/actionlib))
* generate_messages 

## [Building a ROS Package](http://wiki.ros.org/ROS/Tutorials/BuildingPackages)


## Reference
* [Creating a ROS Package](http://wiki.ros.org/ROS/Patterns/Communication)
* [Specification of package manifest format (package.xml)](http://www.ros.org/reps/rep-0127.html#version)
* [Creating a ROS Package and Node](https://github.com/ros-industrial/industrial_training/wiki/Creating-a-ROS-Package-and-Node)

_This page is under construction_

_Last edited by Sophia Nielsen 7/19/2017_