# My Autonomous Aerial Systems Learning Project

这是一个用于学习**自主飞行系统（Autonomous Aerial Systems）**的仓库，目前还处于初始化阶段。

## 当前状态

- 目前仓库只有最基础的项目文件（`README.md`、`.gitignore`）。
- 还没有代码目录（如 `src/`、`sim/`、`docs/`）和可执行模块。

## 建议的目标结构（下一步可按此落地）

```text
.
├── README.md                  # 项目总览与快速开始
├── docs/                      # 学习笔记、路线图、术语表
│   └── onboarding.md          # 新人上手说明（本次新增）
├── theory/                    # 控制、状态估计、规划等理论推导与实验
├── simulation/                # 仿真环境与场景脚本（Gazebo/AirSim/PX4 SITL）
├── flight_stack/              # 自动驾驶栈配置（PX4/ArduPilot）
├── perception/                # 视觉、SLAM、目标检测相关实验
├── planning_control/          # 路径规划、轨迹跟踪、MPC/PID实验
├── datasets/                  # 小规模样例数据与数据说明
├── tools/                     # 数据处理、可视化、评测脚本
└── experiments/               # 按日期/主题归档的实验记录
```

> 说明：上面的结构是推荐方案，便于后续逐步演进为“可复现实验 + 可沉淀知识”的学习型工程仓库。
