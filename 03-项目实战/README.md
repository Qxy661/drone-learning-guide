# 03 - 项目实战

## 项目列表

| 项目 | 仓库 | 核心技术 | 代码量 |
|------|------|---------|-------|
| 手势识别控制 | [drone-gesture](https://github.com/Qxy661/drone-gesture) | MediaPipe + 状态机 | ~1200行 |
| 自主导航 | [drone-nav](https://github.com/Qxy661/drone-nav) | A*/RRT/DWA | ~1000行 |
| 视觉跟踪 | [drone-vision](https://github.com/Qxy661/drone-vision) | YOLOv8 + 卡尔曼 | ~1300行 |
| 精准降落 | [drone-landing](https://github.com/Qxy661/drone-landing) | ArUco + PnP | ~800行 |

## 学习顺序

1. **drone-gesture** - 最简单，理解 ROS2 节点通信
2. **drone-nav** - 纯算法，不依赖硬件
3. **drone-vision** - 视觉处理 + 滤波
4. **drone-landing** - 综合应用

## 每个项目怎么学

1. **先读 README** - 了解功能和架构
2. **读代码** - 从入口文件开始，追踪数据流
3. **跑测试** - 运行单元测试，理解输入输出
4. **画图** - 画节点关系图、数据流图
5. **写笔记** - 每个模块写 3 句话总结
