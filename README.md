# slam-deep-dive[README.md](https://github.com/user-attachments/files/36032191/README.md)
# SLAM Deep Dive

> 研一 · 车辆工程专硕 · 智能驾驶 / SLAM 定位
> 12 周（2026.12.09 – 2027.02.28）从零实现一个 LiDAR 里程计，并在 KITTI 上评测。

## 我是谁

- 武汉理工大学 车辆工程 专硕 研一（计算机本科）
- 方向：智能驾驶 / SLAM 定位
- 目标：3 个月内做一个能讲清原理、能复现结果的 SLAM 项目

## 这个仓库做什么

**Mini-LO**：从零实现一个 LiDAR 里程计。

```
点云预处理 → ICP 配准 → 运动模型 → 关键帧 → 局部地图 → 位姿累积 → evo 评测
```

不是"跑通 FAST-LIO2"，而是每一行代码都能解释。

## 12 周目标

| 时间 | 目标 | 交付物 |
|---|---|---|
| W0 12.09–12.13 | Windows 上跑通 Python ICP | ICP 对比图 + 1 页笔记 |
| W1 12.14–12.20 | WSL2 + C++/Eigen ICP | C++ ICP 的 RMSE 对比 |
| W2 12.21–12.27 | LiDAR 里程计 v1 | KITTI 轨迹 + ATE |
| W3 12.28–01.03 | 工程化 + ROS2 | rosbag 回放 + 轨迹 |
| W4 01.04–01.10 | 考试周缓冲 | 3 页设计说明 |
| W5 01.11–01.17 | IMU + ESKF 原理 | ESKF 仿真曲线 |
| W6 01.18–01.24 | FAST-LIO2 复现 | 地图 + 代码笔记 |
| W7 01.25–01.31 | 三算法对比 + 失败分析 | 对比表 + 图 |
| W8 02.01–02.07 | 春节 + 选题 | 1 页 proposal |
| W9 02.08–02.14 | 实验 | 结果表 + 失败案例 |
| W10 02.15–02.21 | 报告 + 汇报 | 10 页报告 + Slides + 视频 |
| W11 02.22–02.28 | 简历 + 求职 | 简历 + JD 差距表 |

## 本周（W0）

- [ ] 建仓库、写 README（就是现在），然后 commit
- [ ] 装 Python + Open3D，跑合成点云 ICP
- [ ] 用 NumPy 写 SVD ICP，和 Open3D 对比
- [ ] 在 KITTI 上跑两帧 ICP
- [ ] 写 1 页 ICP 笔记

**本周 demo**：ICP 前后对比图 + 1 页笔记

## 今天

今天只做一件事：把 README 写完并 commit。

## 目录结构（预期）

```
slam-deep-dive/
├── README.md
├── notes/              # 每周笔记、原理清单
│   ├── w0_icp.md
│   └── ...
├── py/                 # Python 快速验证（W0）
│   └── icp_demo.py
├── cpp/                # C++ 核心实现（W1 起）
│   ├── CMakeLists.txt
│   └── src/
├── data/               # 数据（不进 git，见 .gitignore）
└── results/            # 轨迹、图、评测结果
```

## 环境

| 阶段 | 环境 |
|---|---|
| W0 | Windows 11 + Python 3.10+ |
| W1 起 | WSL2 Ubuntu 22.04 |
| W3 起 | ROS2 / Docker（按需） |
| W6 起 | Docker/ROS1 或实验室服务器（按需） |

## 进度

- [x] 12.09 建仓库、写 README
- [ ] 12.13 W0 完成：Python ICP
- [ ] 12.20 W1 完成：C++ ICP
- [ ] 12.27 W2 完成：KITTI 轨迹 + ATE
- [ ] 01.03 W3 完成：ROS2 节点
- [ ] 01.24 W6 完成：FAST-LIO2
- [ ] 02.21 W10 完成：报告 + 视频
- [ ] 02.28 W11 完成：简历 + JD 表

## 联系

- 邮箱：15036096185@163.com
- 备注：欢迎交流、指导、内推。
