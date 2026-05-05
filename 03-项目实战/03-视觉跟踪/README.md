# drone-vision 项目详解

## 代码结构

```
drone_vision/
├── camera_model.py        # 相机模型
├── kalman_tracker.py      # 卡尔曼滤波跟踪
├── target_detector.py     # 目标检测
├── yolo_detector.py       # YOLOv8 检测
├── visual_servo.py        # 视觉伺服
└── tracking_manager.py    # 跟踪管理
```

## 核心算法

### 卡尔曼滤波 (kalman_tracker.py)

```python
# 状态: [x, y, vx, vy]
# 观测: [x, y]

def predict(self):
    # 状态预测
    self.x = F @ self.x
    # 协方差预测
    self.P = F @ self.P @ F.T + Q

def update(self, z):
    # 卡尔曼增益
    K = self.P @ H.T @ inv(H @ self.P @ H.T + R)
    # 状态更新
    self.x = self.x + K @ (z - H @ self.x)
    # 协方差更新
    self.P = (I - K @ H) @ self.P
```

### 视觉伺服 (visual_servo.py)

```python
def compute_velocity(self, target_pixel, image_center):
    # 像素误差
    dx = target_pixel[0] - image_center[0]
    dy = target_pixel[1] - image_center[1]

    # PID 控制
    vx = self.pid_x.update(dx)
    vy = self.pid_y.update(dy)

    return vx, vy
```

## 学习要点

1. 理解针孔相机模型: u = fx * X/Z + cx
2. 理解卡尔曼滤波的 5 个公式
3. 理解多目标跟踪的数据关联
4. 理解 PID 视觉伺服的原理

## 运行测试

```bash
python3 test/test_camera_model.py
python3 test/test_kalman.py
```
