# 无人机自主飞行学习指南

从零开始，一步步搭建完整的无人机自主飞行开发环境，学习 ROS2 + 飞控 + 视觉 + 导航。

## 这是什么

这是一份**操作手册**，不是理论教材。每一步都有具体的命令，跟着做就行。

## 你需要什么

- 一台 Windows 电脑 (建议 16GB 内存)
- 网络连接
- 每周 5-15 小时学习时间
- 3 个月时间

## 学习路线

```
Week 1-2: 环境搭建 + 读代码
    |
Week 3-4: 跑仿真 + 理解控制
    |
Week 5-8: 深入算法 + 手推公式
    |
Week 9-12: 项目打磨 + 面试准备
```

## 目录结构

```
00-环境搭建/
    01-WSL2安装.md          # Windows 用户必看
    02-Ubuntu配置.md        # Ubuntu 基础环境
    03-ROS2安装.md          # ROS2 Humble 安装
    04-MAVROS安装.md        # MAVROS 安装
    05-PX4仿真环境.md       # PX4 SITL + Gazebo
    06-常见问题.md          # 踩坑记录

01-ROS2基础/
    01-ROS2核心概念.md      # Node/Topic/Service/Action
    02-第一个ROS2包.md      # 从零创建一个包
    03-话题通信.md          # Publisher/Subscriber
    04-服务通信.md          # Service Client/Server
    05-Launch文件.md        # 启动文件编写
    06-参数系统.md          # 参数配置

02-飞控基础/
    01-MAVLink协议.md       # MAVLink 消息结构
    02-MAVROS通信.md        # ROS2 <-> MAVLink 桥接
    03-飞行模式.md          # ArduCopter 飞行模式
    04-解锁与起飞.md        # Arm/Takeoff/Land
    05-位置与速度控制.md    # Setpoint 控制

03-项目实战/
    01-手势识别控制/        # drone-gesture 项目详解
    02-自主导航/            # drone-nav 项目详解
    03-视觉跟踪/            # drone-vision 项目详解
    04-精准降落/            # drone-landing 项目详解

04-算法深入/
    01-PID控制.md           # PID 原理 + 调参
    02-卡尔曼滤波.md       # KF 公式推导 + 代码
    03-路径规划.md          # A*/RRT/RRT*/DWA
    04-相机模型.md          # 针孔模型 + PnP
    05-视觉伺服.md          # IBVS/PBVS

05-面试准备/
    01-简历项目描述.md      # 精炼的项目描述
    02-常见面试问题.md      # 项目+基础问题
    03-手推公式.md          # 面试需要手推的公式
