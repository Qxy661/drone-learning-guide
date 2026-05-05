# 05 - Launch 文件

## 什么是 Launch 文件

Launch 文件用于同时启动多个节点，配置参数。

## Python Launch 文件

创建 `launch/my_launch.py`：

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='my_package',
            executable='my_node',
            name='talker',
            output='screen',
        ),
        Node(
            package='my_package',
            executable='listener',
            name='listener',
            output='screen',
        ),
    ])
```

## 带参数的 Launch

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        DeclareLaunchArgument(
            'speed',
            default_value='1.0',
            description='Movement speed'
        ),
        Node(
            package='my_package',
            executable='my_node',
            parameters=[{
                'speed': LaunchConfiguration('speed'),
            }],
        ),
    ])
```

## 从 YAML 加载参数

```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    config = os.path.join(
        get_package_share_directory('my_package'),
        'config',
        'params.yaml'
    )

    return LaunchDescription([
        Node(
            package='my_package',
            executable='my_node',
            parameters=[config],
        ),
    ])
```

## 条件启动

```python
from launch.actions import IfCondition
from launch.substitutions import LaunchConfiguration

# 只在 test_mode=true 时启动
Node(
    package='my_package',
    executable='debug_node',
    condition=IfCondition(LaunchConfiguration('test_mode')),
)
```

## 运行 Launch

```bash
# 运行
ros2 launch my_package my_launch.py

# 带参数
ros2 launch my_package my_launch.py speed:=2.0
```

## 项目中的 Launch 文件

每个项目都有 launch 文件：

```bash
# drone-gesture
ros2 launch drone_gesture gesture_full.launch.py test_mode:=true

# drone-nav
ros2 launch drone_nav nav_test.launch.py

# drone-vision
ros2 launch drone_vision vision_test.launch.py

# drone-landing
ros2 launch drone_landing landing_test.launch.py
```

## 下一步

→ [06-参数系统.md](06-参数系统.md)
