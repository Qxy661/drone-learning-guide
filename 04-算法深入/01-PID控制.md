# 01 - PID 控制

## 什么是 PID

PID 是最常用的反馈控制器。它根据误差来调整输出。

```
误差 = 目标值 - 当前值
输出 = Kp * 误差 + Ki * 误差积分 + Kd * 误差微分
```

## 三个分量

### P (比例)

```python
P = Kp * error
```

- 误差越大，输出越大
- 响应快，但会有稳态误差

### I (积分)

```python
I = Ki * integral(error)
```

- 消除稳态误差
- 但会导致超调

### D (微分)

```python
D = Kd * d(error)/dt
```

- 抑制振荡
- 但对噪声敏感

## 代码实现

```python
class PIDController:
    def __init__(self, kp, ki, kd, limit=None):
        self.kp = kp
        self.ki = ki
        self.kd = kd
        self.limit = limit
        self.integral = 0
        self.prev_error = 0

    def update(self, error, dt=0.1):
        # 比例
        p = self.kp * error

        # 积分 (带抗饱和)
        self.integral += error * dt
        i = self.ki * self.integral

        # 微分
        d = self.kd * (error - self.prev_error) / dt
        self.prev_error = error

        # 输出
        output = p + i + d

        # 限幅
        if self.limit:
            output = max(-self.limit, min(self.limit, output))

        return output
```

## 调参方法

### Ziegler-Nichols 方法

1. 设 Ki=0, Kd=0
2. 慢慢增大 Kp，直到系统开始振荡
3. 记录此时的 Kp (Ku) 和振荡周期 (Tu)
4. 按公式计算:

| 控制器 | Kp | Ki | Kd |
|--------|-----|-----|-----|
| P | 0.5*Ku | 0 | 0 |
| PI | 0.45*Ku | 0.54*Ku/Tu | 0 |
| PID | 0.6*Ku | 1.2*Ku/Tu | 0.075*Ku*Tu |

### 手动调参

```
先P后D再I:
P 从小到大 -> 响应变快 -> 出现振荡就停
D 从小到大 -> 抑制振荡 -> 噪声变大就停
I 从小到大 -> 消除稳态误差 -> 超调变大就停
```

## 项目中的 PID

### 视觉伺服 (visual_servo.py)

```python
# 水平位置误差 -> 速度命令
vx = pid_x.update(target_x - center_x)
vy = pid_y.update(target_y - center_y)
```

### 精准降落 (landing_controller.py)

```python
# 级联 PID
# 外环: 位置误差 -> 速度命令
vx = pid_pos.update(pos_error_x)
# 内环: 速度误差 -> 姿态命令
roll = pid_vel.update(vx - current_vx)
```

## 练习

在 PX4 SITL 中:

1. 只用 P 控制，观察振荡
2. 加 D，观察振荡减弱
3. 加 I，观察稳态误差消除
4. 记录每组参数的响应曲线

## 资源

- B站: DR_CAN PID 教程
- 书: 《自动控制原理》胡寿松 第1-3章
