## Install into system, /opt/ros
> http://wiki.ros.org/catkin/commands/catkin_make

```bash
sudo su
sudo catkin_make -DCMAKE_INSTALL_PREFIX=/opt/ros/<your-distro> install
```