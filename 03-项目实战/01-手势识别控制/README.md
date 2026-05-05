# drone-gesture 项目详解

## 代码结构

```
drone_gesture/
├── gesture_definitions.py    # 手势定义
├── gesture_recognizer.py     # 手势识别节点
├── gesture_commander.py      # 手势->命令映射
├── gesture_velocity_controller.py  # 连续速度控制
├── safety_monitor.py         # 安全监控
└── diagnostics.py            # 系统诊断
```

## 数据流

```
摄像头 -> gesture_recognizer -> /gesture 话题
                                    |
                    +---------------+---------------+
                    |               |
            gesture_commander  gesture_velocity_controller
                    |               |
                    +-------+-------+
                            |
                        MAVROS -> 飞控
```

## 核心算法

### 手势识别 (gesture_definitions.py)

基于 MediaPipe 21 个手部关键点：

```python
# 关键点索引
WRIST = 0
THUMB_TIP = 4
INDEX_TIP = 8
MIDDLE_TIP = 12
RING_TIP = 16
PINKY_TIP = 20

# 判断手指是否伸直
def is_finger_extended(landmarks, finger_tip, finger_pip):
    return landmarks[finger_tip].y < landmarks[finger_pip].y
```

### 状态机 (gesture_commander.py)

```
IDLE -> (张开手掌) -> ARMING -> TAKING_OFF -> HOVERING
HOVERING -> (握拳) -> LANDING -> DISARMING -> IDLE
HOVERING -> (竖拇指) -> MOVING -> HOVERING (超时)
```

### 速度映射 (gesture_velocity_controller.py)

```python
# 低通滤波
filtered = alpha * new + (1 - alpha) * filtered

# 死区
if abs(value) < threshold: value = 0

# sigmoid 映射
velocity = max_vel * tanh(sensitivity * hand_velocity)
```

## 学习要点

1. 理解 MediaPipe 手部关键点的排列
2. 理解状态机的设计模式
3. 理解低通滤波/死区/sigmoid 的作用
4. 理解 MAVROS 的服务和话题使用

## 运行测试

```bash
# 独立测试 (不需要 ROS2)
python3 drone_gesture/test_gesture_standalone.py
```
