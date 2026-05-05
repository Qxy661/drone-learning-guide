# 04 - MAVROS 安装

## 什么是 MAVROS

MAVROS 是 ROS2 和 MAVLink 之间的桥梁。它让你可以用 ROS2 的话题和服务控制飞控。

```
ROS2 节点 <-> MAVROS <-> MAVLink <-> 飞控 (ArduCopter/PX4)
```

## 安装

```bash
sudo apt install -y \
    ros-humble-mavros \
    ros-humble-mavros-msgs \
    ros-humble-mavros-extras

# 安装 pymavlink
pip install pymavlink
```

## 安装 GeographicLib 数据

MAVROS 需要地理数据来处理 GPS：

```bash
# 下载安装脚本
wget https://raw.githubusercontent.com/mavlink/mavros/master/mavros/scripts/install_geographiclib_datasets.sh

# 运行安装
sudo bash install_geographiclib_datasets.sh
```

> 这个过程需要几分钟，耐心等待。

## 验证安装

```bash
# 检查 MAVROS 包
ros2 pkg list | grep mavros

# 查看 MAVROS 提供的话题
ros2 topic list | grep mavros
```

## MAVROS 核心话题

```bash
# 状态
/mavros/state              # 飞控连接状态
/mavros/battery            # 电池状态
/mavros/global_position/global  # GPS 位置
/mavros/local_position/pose     # 局部位置 (ENU)

# 控制
/mavros/setpoint_position/local  # 位置设定点
/mavros/setpoint_velocity/cmd_vel # 速度设定点
/mavros/setpoint_attitude        # 姿态设定点

# 服务
/mavros/cmd/arming         # 解锁/锁定
/mavros/set_mode           # 切换飞行模式
```

## 连接飞控

### 串口连接 (真机)

```bash
# 查看串口
ls /dev/ttyUSB*
ls /dev/ttyACM*

# 启动 MAVROS (连接飞控)
ros2 launch mavros px4.launch.py fcu_url:=serial:///dev/ttyUSB0:57600
```

### UDP 连接 (仿真)

```bash
# 连接 PX4 SITL
ros2 launch mavros px4.launch.py fcu_url:=udp://14540@14556
```

## 测试 MAVROS

```bash
# 启动 MAVROS (不连飞控)
ros2 launch mavros px4.launch.py fcu_url:=udp://14540@14556

# 查看连接状态
ros2 topic echo /mavros/state
```

## 下一步

→ [05-PX4仿真环境.md](05-PX4仿真环境.md)
