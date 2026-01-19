# 列车调度优化项目

## 项目概述

这是一个基于深度强化学习（DDPG算法）的列车运行优化系统，用于课程设计实践。项目通过模拟列车在轨道上的运行过程，使用强化学习智能体学习最优的控制策略，以平衡舒适性、运行时间和能耗等多个目标。

## 项目结构

```
keshe/
├── railway-optimize/railway-optimize/    # Python代码实现
│   ├── subway.py                         # 主程序：DDPG算法和训练流程
│   ├── train_env_final.py                # 列车运行环境模拟
│   └── rl_utils.py                       # 强化学习工具函数
└── 列车调度/列车调度/                     # 课程设计文档
    ├── 列车与调度系统实践课程设计.docx   # 课程设计报告
    ├── 调度课设.docx                     # 调度课设文档
    ├── 调度课设答辩.pptx                 # 答辩演示文稿
    └── *.png                             # 实验结果图表
```

## 技术栈

- **深度学习框架**: PyTorch
- **强化学习算法**: DDPG (Deep Deterministic Policy Gradient)
- **数值计算**: NumPy
- **可视化**: Matplotlib
- **进度显示**: tqdm

## 核心组件

### 1. 列车环境 (`train_env_final.py`)
- 模拟列车在2000米轨道上的运行过程
- 状态空间：位置(x)和速度(v)
- 动作空间：加速度控制（连续值）
- 根据不同路段的坡度变化调整速度限制
- 奖励函数包含：
  - `r1_comfort`: 舒适性奖励（惩罚动作变化）
  - `r2_time_lim`: 时间奖励
  - `r3_power`: 能耗奖励
  - `final`: 完成奖励

### 2. DDPG智能体 (`subway.py`)
- **PolicyNet**: 策略网络，输出连续动作
- **QValueNet**: 价值网络，评估状态-动作价值
- **DDPG类**: 包含Actor-Critic网络、经验回放、软更新机制

### 3. 工具函数 (`rl_utils.py`)
- `ReplayBuffer`: 经验回放缓冲区
- `train_off_policy_agent`: 离策略训练循环
- `moving_average`: 移动平均计算

## 运行方式

### 依赖安装
确保安装以下依赖：
```
pip install torch numpy matplotlib tqdm
```

### 训练模型
运行主程序开始训练：
```bash
cd railway-optimize\railway-optimize
python subway.py
```

### 训练参数（在`subway.py`中配置）
- `num_episodes`: 训练回合数（默认2000）
- `hidden_dim`: 隐藏层维度（64）
- `gamma`: 折扣因子（0.98）
- `tau`: 软更新参数（0.005）
- `buffer_size`: 经验回放缓冲区大小（1000）
- `batch_size`: 批次大小（64）
- `sigma`: 探索噪声标准差（0.01）
- `actor_lr`: Actor学习率（3e-4）
- `critic_lr`: Critic学习率（3e-3）

### 输出结果
训练完成后将生成两个图表：
1. **Returns图表**: 显示各回合的累积奖励变化
2. **x-v图表**: 显示优化后列车在轨道上位置-速度的关系曲线

## 开发规范

### 代码风格
- 使用Python类型提示
- 遵循PEP 8代码规范
- 类名使用大驼峰命名法（如`PolicyNet`）
- 函数和变量使用小写加下划线（如`take_action`）

### 关键注意事项
1. **状态维度处理**: 在`take_action`方法中，状态转换为tensor时需要使用`[state]`扩展维度
2. **动作限制**: 动作值通过`tanh`函数映射到`[-action_bound, action_bound]`区间
3. **速度限制**: 根据不同路段动态调整最大速度（14.4, 20.5, 13.3 m/s）
4. **训练监控**: 使用`tqdm`显示训练进度，每10个回合更新一次统计信息

### 扩展建议
- 可调整权重因子`p1`, `p2`, `p3`来平衡不同优化目标
- 可修改轨道参数（坡度`i1-i4`）来适应不同场景
- 可调整网络架构（层数、神经元数量）来提升性能
- 可增加保存/加载模型功能以持久化训练结果

## 环境变量
- 支持CUDA加速（自动检测并使用GPU）
- 随机种子固定为0以确保可复现性