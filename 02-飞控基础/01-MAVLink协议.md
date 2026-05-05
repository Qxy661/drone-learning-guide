# 01 - MAVLink 协议

## 什么是 MAVLink

MAVLink 是无人机通信的标准协议。飞控和地面站/机载电脑之间通过 MAVLink 交换数据。

## 消息结构

```
| 起始位 | 长度 | 序列 | 系统ID | 组件ID | 消息ID | 数据 | 校验 |
|  0xFE  |  6   |  7   |   8    |   9    |  10    | 11+  | CRC  |
```

## 消息类型

### 心跳 (Heartbeat)

```python
# HEARTBEAT (ID: 0)
# 飞控每隔 1 秒发送一次
# 包含: 飞行模式, 解锁状态, 系统类型
```

### 命令 (Command)

```python
# COMMAND_LONG (ID: 76)
# 用于发送命令: 解锁, 切模式, 起飞等

# 示例: 解锁
command = COMMAND_LONG()
command.command = MAV_CMD_COMPONENT_ARM_DISARM
command.param1 = 1  # 1=解锁, 0=锁定
```

### 设定点 (Setpoint)

```python
# SET_POSITION_TARGET_LOCAL_NED (ID: 84)
# 设置目标位置/速度/加速度

# 示例: 位置控制
target = SET_POSITION_TARGET_LOCAL_NED()
target.x = 10.0  # 北 (米)
target.y = 5.0   # 东 (米)
target.z = -3.0  # 下 (米, 负=上)
```

## MAVROS 如何处理

```
ROS2 话题/服务 --> MAVROS --> MAVLink 消息 --> 飞控

飞控 --> MAVLink 消息 --> MAVROS --> ROS2 话题
```

## 常用 MAVLink 消息

| 消息 | ID | 方向 | 用途 |
|------|-----|------|------|
| HEARTBEAT | 0 | 双向 | 心跳, 状态 |
| ATTITUDE | 30 | 飞控-> | 姿态 |
| LOCAL_POSITION_NED | 32 | 飞控-> | 位置 |
| COMMAND_LONG | 76 | ->飞控 | 命令 |
| SET_POSITION_TARGET | 84 | ->飞控 | 位置设定 |
| SET_MODE | 11 | ->飞控 | 切模式 |

## 在 ROS2 中使用

你不需要直接处理 MAVLink，MAVROS 帮你做了转换：

```python
# 位置控制 (MAVROS 自动转为 MAVLink)
pub = self.create_publisher(
    PoseStamped, '/mavros/setpoint_position/local', 10)

# 解锁 (MAVROS 自动转为 MAVLink)
client = self.create_client(
    CommandBool, '/mavros/cmd/arming')
```

## 调试 MAVLink

```bash
# 查看 MAVROS 收到的消息
ros2 topic echo /mavros/state

# 使用 QGroundControl 查看
# 下载: https://qgroundcontrol.com/
```

## 下一步

→ [02-MAVROS通信.md](02-MAVROS通信.md)
