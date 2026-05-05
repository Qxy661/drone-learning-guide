# drone-landing 项目详解

## 代码结构

```
drone_landing/
├── aruco_pose.py          # ArUco 检测 + PnP 位姿
├── landing_detector.py    # 检测节点
├── landing_controller.py  # 降落控制器
└── mission_planner.py     # 任务规划
```

## 核心算法

### ArUco 检测 (aruco_pose.py)

```python
# 检测 ArUco 标记
corners, ids, rejected = aruco.detectMarkers(image, dictionary)

# PnP 位姿估计
success, rvec, tvec = cv2.solvePnP(
    object_points,   # 3D 点 (标记坐标系)
    image_points,    # 2D 点 (像素坐标)
    camera_matrix,   # 相机内参
    dist_coeffs      # 畸变系数
)
```

### 级联 PID (landing_controller.py)

```python
# 水平位置 -> 水平速度
vx = pid_horizontal_x.update(error_x)
vy = pid_horizontal_y.update(error_y)

# 水平速度 -> 倾斜角
roll = pid_velocity_x.update(vx - current_vx)
pitch = pid_velocity_y.update(vy - current_vy)

# 高度 -> 垂直速度
vz = pid_altitude.update(error_z)
```

### 降落阶段

```python
if altitude > 3.0:
    phase = COARSE    # 粗定位
elif altitude > 1.0:
    phase = FINE      # 精对准
elif altitude > 0.3:
    phase = DESCENT   # 稳定下降
elif altitude > 0.1:
    phase = FLARE     # 缓冲着陆
else:
    phase = LANDED    # 完成
```

## 学习要点

1. 理解 ArUco 标记的检测原理
2. 理解 PnP 问题: 2D-3D 对应 -> 6DOF 位姿
3. 理解级联 PID 的设计思想
4. 理解不同降落阶段的控制策略

## 运行测试

```bash
python3 test/test_aruco_pose.py
```
