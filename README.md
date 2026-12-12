# ROS 2 beginner packages

Practice packages from learning ROS 2 (Jazzy): a first node, a publisher and a subscriber, in C++ and in Python.

| Package | Executable | What it does |
|---|---|---|
| `my_cpp_pkg` | `cpp_node` | first node (`my_first_node`), logs a counter every second |
| `my_cpp_pkg` | `robot_news_station` | publishes `example_interfaces/String` on `robot_news` every 0.5 s |
| `my_cpp_pkg` | `smartphone` | subscribes to `robot_news` and logs each message |
| `my_py_pkg` | `my_first_node` | first node, logs a counter every second |
| `my_py_pkg` | `robot_news_station` | publishes `example_interfaces/String` on `robot_news` every 0.5 s |
| `my_py_pkg` | `smartphone` | subscribes to `robot_news` and logs each message |

`src/my_cpp_pkg/src/templete_cpp_node.cpp` is an empty node template, not built.

## Build and run

```bash
source /opt/ros/jazzy/setup.bash
colcon build
source install/setup.bash

ros2 run my_py_pkg robot_news_station     # terminal 1
ros2 run my_cpp_pkg smartphone            # terminal 2
```

The ATLAS industrial digital twin that used to live here moved to
[Gengo250/atlas-digital-twin](https://github.com/Gengo250/atlas-digital-twin).
