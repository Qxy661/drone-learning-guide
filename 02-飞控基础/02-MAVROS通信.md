# 02 - MAVROS 通信详解

## MAVROS 架构

```
┌─────────────────────────────────────────┐
│                ROS2                      │
│  ┌──────────┐  ┌──────────┐            │
│  │ 发布者    │  │ 订阅者    │            │
│  └────┬─────┘  └────▲─────┘            │
│       │              │                   │
│  ┌────▼──────────────┴─────┐            │
│  │         MAVROS           │            │
│  │  (MAVLink<->ROS2 桥接)   │            │
│  └────────────┬─────────────┘            │
└───────────────┼──────────────────────────┘
                │ MAVLink
         ┌──────▼───────┐
         │    飞控       │
         │  (ArduCopter) │
         └──────────────┘
```

## 核心话题

### 状态监控

```bash
# 飞控状态
ros2 topic echo /mavros/state
# 输出: connected, armed, guided, mode

# 电池状态
ros2 topic echo /mavros/battery
# 输出: voltage, remaining

# 位置 (ENU)
ros2 topic echo /mavros/local_position/pose
# 输出: position (x, y, z), orientation (四元数)
```

### 位置控制

```python
from geometry_msgs.msg import PoseStamped

# 发布位置设定点
msg = PoseStamped()
msg.header.frame_id = 'map'
msg.pose.position.x = 10.0  # 东 (米)
msg.pose.position.y = 5.0   # 北 (米)
msg.pose.position.z = 3.0   # 上 (米)
self.pos_pub.publish(msg)
```

### 速度控制

```python
from geometry_msgs.msg import TwistStamped

# 发布速度设定点
msg = TwistStamped()
msg.twist.linear.x = 1.0   # 前进 (m/s)
msg.twist.linear.y = 0.0   # 右 (m/s)
msg.twist.linear.z = 0.5   # 上 (m/s)
msg.twist.angular.z = 0.1  # 偏航角速度 (rad/s)
self.vel_pub.publish(msg)
```

## 核心服务

### 解锁/锁定

```python
from mavros_msgs.srv import CommandBool

# 解锁
req = CommandBool.Request()
req.value = True
self.arming_client.call_async(req)

# 锁定
req.value = False
self.arming_client.call_async(req)
```

### 切换飞行模式

```python
from mavros_msgs.srv import SetMode

# 切 GUIDED 模式
req = SetMode.Request()
req.custom_mode = 'GUIDED'
self.set_mode_client.call_async(req)

# 切 LAND 模式
req.custom_mode = 'LAND'
self.set_mode_client.call_async(req)
```

## 坐标系

MAVROS 使用 ENU 坐标系：

```
      北 (Y)
       ^
       |
       |
西 ----+----> 东 (X)
       |
       |
       v
      南

Z 轴: 向上为正
```

飞控使用 NED 坐标系，MAVROS 自动转换。

## 连接配置

### 串口 (真机)

```bash
ros2 launch mavros px4.launch.py fcu_url:=serial:///dev/ttyUSB0:57600
```

### UDP (仿真)

```bash
ros2 launch mavros px4.launch.py fcu_url:=udp://14540@14556
```

### TCP

```bash
ros2 launch mavros px4.launch.py fcu_url:=tcp://192.168.1.100:5760
```

## 下一步

→ [03-飞行模式.md](03-飞行模式.md)
