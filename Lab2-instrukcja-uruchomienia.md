w folderze dev_ws:

source install/setup.bash

colcon build --symlink-install --packages-select my_urdf

ros2 launch my_urdf demo.launch.py

w drugim termianalu:

rviz2 -d ~/dwornik_matysek/dev_ws/install/my_urdf/share/my_urdf/robot.rviz

