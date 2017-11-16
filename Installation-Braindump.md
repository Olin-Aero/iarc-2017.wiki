> To be cleaned up later into a guide for reproducible install of dev environment.

- We use ROS Kinetic Kame
- IARC repo must be placed inside of a [catkin workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) (e.g. `~/catkin_ws`)
    - run `source devel/setup.bash` after you `catkin_make`, otherwise you won't have the right package path environment variables!
- Additional ROS Packages:
```
sudo apt-get install ros-kinetic-teleop-twist-keyboard
sudo apt-get install ros-kinetic-ardrone-autonomy
```
- Clone the iarc repo into the `src` folder of your catkin workspace (e.g. `~/catkin_ws/src`)