# drone-nav 项目详解

## 代码结构

```
drone_nav/
├── path_planner.py        # A*/RRT/RRT* 全局规划
├── dwa_planner.py         # DWA 局部避障
├── coordinate_utils.py    # 坐标转换
├── waypoint_navigator.py  # 航点导航
├── mission_manager.py     # 任务管理
└── obstacle_map.py        # 障碍物地图
```

## 核心算法

### A* 算法 (path_planner.py)

```python
def plan(self, start, goal):
    open_set = PriorityQueue()
    open_set.put((0, start))
    came_from = {}
    g_score = {start: 0}
    f_score = {start: self.heuristic(start, goal)}

    while not open_set.empty():
        current = open_set.get()[1]
        if current == goal:
            return self.reconstruct_path(came_from, current)

        for neighbor in self.get_neighbors(current):
            tentative_g = g_score[current] + self.cost(current, neighbor)
            if tentative_g < g_score.get(neighbor, float('inf')):
                came_from[neighbor] = current
                g_score[neighbor] = tentative_g
                f_score[neighbor] = tentative_g + self.heuristic(neighbor, goal)
                open_set.put((f_score[neighbor], neighbor))
```

### DWA 算法 (dwa_planner.py)

```python
def plan(self, state, goal, obstacles):
    # 1. 计算动态窗口
    Vs = self.calc_dynamic_window(state.v, state.w)

    # 2. 采样速度
    candidates = self.sample_velocities(Vs)

    # 3. 评估每条轨迹
    best_score = -inf
    for v, w in candidates:
        trajectory = self.simulate(state, v, w)
        score = self.evaluate(trajectory, goal, obstacles)
        if score > best_score:
            best_score = score
            best_v, best_w = v, w

    return best_v, best_w
```

## 学习要点

1. 理解 A* 的 f=g+h 含义
2. 理解 RRT 的随机采样 + 目标偏向
3. 理解 RRT* 的 rewire 优化
4. 理解 DWA 的速度空间采样 + 轨迹评价
5. 理解全局规划 vs 局部规划的区别

## 运行测试

```bash
python3 test/test_path_planner.py
python3 test/test_dwa.py
```
