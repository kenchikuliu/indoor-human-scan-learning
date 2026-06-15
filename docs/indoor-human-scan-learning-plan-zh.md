# 室内人工扫描经验学习方案

日期：2026-06-15

## 0. 结论

这个方向可行，而且已有相关研究支撑。最稳的路线不是直接让无人机端到端学习电机控制，而是先学习人的**扫描决策经验**：

```text
当前位姿 + 当前已扫描地图 + 未覆盖区域 + 重建/SLAM质量
    -> 下一步扫描点 / 下一视角 / 是否补扫 / 是否停止
```

然后再把这个高层扫描策略接到无人机 waypoint 控制器上。

推荐路线：

```text
人工扫描轨迹
    -> 轨迹/动作提取
    -> 室内扫描决策环境
    -> 行为克隆 BC / GAIL 预训练
    -> PufferLib PPO 强化学习微调
    -> 在保留场景上评估
    -> 接入无人机 waypoint 控制
```

## 1. 相关工作读后结论

### 1.1 Active SLAM

代表工作：Placed et al., "A Survey on Active Simultaneous Localization and Mapping", IEEE T-RO 2023, arXiv:2207.00254.

核心启发：

- Active SLAM 不是单纯避障探索，而是为了更准确、更完整建图来规划机器人运动。
- 经典框架通常是：

```text
生成候选动作 -> 评估候选动作价值 -> 执行动作 -> 更新地图
```

对我们来说：

- 第一版不要做黑盒端到端系统。
- 应保留候选视角生成、碰撞检测、地图更新这些显式模块。
- 学习模块先负责“选择哪个候选视角最好”。

### 1.2 Next-Best-View 3D 重建

代表工作：Alsadik et al., "A structured review and taxonomy of next-best-view strategies for 3D reconstruction", 2025.

核心启发：

- NBV 方法分为规则式、信息增益式、采样式、学习式、预测式。
- 学习式 NBV 是合理方向，但必须和强 baseline 比较。

对我们来说：

- 必须实现这些 baseline：

```text
random
frontier exploration
greedy coverage NBV
greedy quality NBV
human replay
```

- 否则没法证明学习人的经验真的有效。

### 1.3 Scan-RL

代表工作：Peralta et al., "Next-Best View Policy for 3D Reconstruction", ECCV Workshop 2020, arXiv:2008.12664.

核心启发：

- 把无人机三维重建看作 RL 的 next-best-view 问题。
- 学的是扫描视角/路径策略，不是底层电机控制。
- 指标不只看最终覆盖率，也看路径距离和扫描步数。

对我们来说：

- action 应该是高层扫描动作：

```text
去某个候选扫描点
朝向某个未覆盖区域
补扫低质量区域
```

- 不应该第一步就让策略输出 thrust / roll / pitch / yaw rate。

### 1.4 GenNBV

代表工作：Chen et al., "GenNBV: Generalizable Next-Best-View Policy for Active 3D Reconstruction", CVPR 2024, arXiv:2402.16174.

核心启发：

- 用 RL 学可泛化 NBV 策略。
- action 可以扩展到 5D 自由视角：

```text
x, y, z, yaw, pitch
```

- state 不只用几何，还可以融合 semantic/action history。
- 评估用 coverage ratio 和 coverage AUC。

对我们来说：

- MVP 先用离散动作。
- 第二版用候选视角选择。
- 成熟版再做连续 5D 视角策略。

### 1.5 GAIL 室内主动探索

代表工作：Dai et al., "Camera view planning based on generative adversarial imitation learning in indoor active exploration", Applied Soft Computing 2022.

核心启发：

- 室内白墙、低纹理走廊会让 ORB-SLAM2 这类视觉 SLAM 丢跟踪。
- 该工作收集人类 view-planning 示范，用 GAIL 学相机视角规划。
- 它把导航图做成包含障碍物和已探索区域的多通道地图。

对我们来说：

- 人工扫描经验是核心资产，不是可有可无。
- 第一版可以学“人怎么转相机/选视角”，不必直接学完整飞行。
- observation 应包含：

```text
障碍物
已探索区域
未探索区域
低纹理/低质量区域
当前朝向
```

### 1.6 Help Me Through

代表工作：Naveed et al., "Help Me Through: Imitation Learning Based Active View Planning to Avoid SLAM Tracking Failures", IEEE T-RO 2025.

核心启发：

- RL 在困难室内过渡场景里容易失败，例如门口、走廊、白墙、进入/离开房间。
- 人类监督/模仿学习可以显著改善 active view planning，避免 SLAM tracking failure。
- 最有价值的示范不是普通直线扫描，而是困难场景中的纠错和视角调整。

对我们来说，应该重点采集/标注：

```text
门口过渡
走廊
白墙/低纹理墙
玻璃/反光
角落
回环位置
丢跟踪恢复
重新进入已扫区域
```

这些片段训练时要过采样。

### 1.7 Active Neural SLAM

代表工作：Chaplot et al., "Learning to Explore using Active Neural SLAM", ICLR 2020, arXiv:2004.05155.

核心启发：

- 系统分层：

```text
Neural SLAM 建图
Global policy 选长期目标
Local policy / planner 执行路径
```

对我们来说：

- 也应该分层：

```text
扫描策略：下一步扫哪里
局部规划：怎么安全走过去
无人机控制：怎么稳定跟踪路径
```

- 学习模块先只做第一层。

### 1.8 ActiveGS / AG-SLAM

代表工作：

- Jin et al., "ActiveGS: Active Scene Reconstruction Using Gaussian Splatting", RA-L 2025, arXiv:2412.17769.
- Jiang et al., "Multimodal LLM Guided Exploration and Active Mapping using Fisher Information", ICCV 2025 / arXiv:2410.17422.

核心启发：

- ActiveGS 用两张地图：

```text
粗 voxel/occupancy map：负责未知区域和避障
3DGS confidence map：负责发现重建差/低置信区域
```

- AG-SLAM 强调 active mapping 不能只看覆盖率，还要看定位不确定性。

对我们来说：

- reward 不能只奖励“去未知区域”。
- 还要惩罚低纹理、低 overlap、容易丢跟踪的位置。
- 后续 3DGS 版本要加入 confidence/uncertainty。

## 2. 系统总架构

建议系统叫 `HumanScanRL`，结构如下：

```text
人工扫描数据
  -> 数据整理 / 位姿对齐 / 场景索引
  -> 人工轨迹转 action label
  -> 扫描环境 IndoorScanGridEnv
  -> baseline: random/frontier/NBV/human replay
  -> BC 行为克隆
  -> PPO 强化学习微调
  -> 评估
  -> 输出 waypoint 给无人机
```

三层解耦：

```text
Layer 1: 扫描决策
  输入地图状态，输出下一扫描点/视角

Layer 2: 局部导航
  规划安全路径到扫描点

Layer 3: 无人机控制
  跟踪路径/悬停/避障
```

第一阶段只做 Layer 1。

## 3. 数据格式

每次人工扫描整理成一个 episode：

```text
dataset/
  scene_0001/
    manifest.json
    poses.csv
    intrinsics.json
    final_map.ply
    final_mesh.obj                  # 可选
    final_3dgs/                     # 可选
    frames/                         # 可选，RGB-D帧
      000000_rgb.png
      000000_depth.png
    slam_log.json                   # 可选，跟踪质量/失败记录
    annotations.json                # 可选，门口/低纹理/失败片段标注
```

`poses.csv`：

```text
timestamp,x,y,z,qx,qy,qz,qw,tracking_state
0.000,0.0,0.0,1.2,0,0,0,1,OK
0.033,0.01,0.0,1.2,0,0,0.003,0.999,OK
```

最小可用数据：

```text
1. 带时间戳的人工扫描位姿
2. 最终点云/mesh/occupancy map
3. 相机内参或近似 FOV
4. 位姿和点云在同一坐标系
```

没有 RGB-D 帧也能做 MVP。没有位姿就不行，必须先恢复轨迹或重新采集。

## 4. 环境设计

### 4.1 MVP：`IndoorScanGridEnv`

先做 2D/2.5D 栅格环境：

```text
分辨率：0.20 m / cell
地图：128 x 128
局部观察：64 x 64
相机水平FOV：90度
相机垂直FOV：60度
最大扫描距离：3-5 m
episode：200-300 个决策步
```

状态通道：

```text
0 occupied                    障碍物/墙/家具
1 free                        可通行区域
2 unknown                     未知区域
3 explored                    已探索区域
4 frontier                    边界区域
5 low_quality                 低质量/需补扫区域
6 revisit_count               重复扫描次数
7 agent_position              当前位置
8 agent_heading               当前朝向
9 tracking_risk               SLAM风险区域，可选
10 human_prior_heatmap        人类常走/常看的区域，可选
```

observation：

```python
obs = {
    "local_map": C x 64 x 64,
    "global_map": C x 128 x 128,
    "pose": [x, y, z, yaw, pitch, remaining_budget],
    "history": last_K_actions
}
```

PufferLib 第一版可以 flatten 成一个 float vector。

### 4.2 step 逻辑

```python
def step(action):
    next_pose = apply_action(current_pose, action)
    collision = collision_check(next_pose)

    if not collision:
        current_pose = next_pose
        visible = raycast(camera_fov, current_pose, scene_map)
        update_coverage(visible)
        update_quality(visible)

    reward = compute_reward()
    done = coverage > target or step_budget_used or collision_too_many
    return obs, reward, done, info
```

## 5. 动作空间

### 5.1 第一版离散动作

```text
0 前进 0.5m
1 后退 0.5m
2 左移 0.5m
3 右移 0.5m
4 上升 0.3m
5 下降 0.3m
6 左转 15度
7 右转 15度
8 抬头 10度
9 低头 10度
10 看最近 frontier
11 看最低质量区域
12 stop
```

优点：

- 容易从人工轨迹反推标签。
- 训练稳定。
- debug 简单。

### 5.2 第二版候选视角选择

每一步由传统方法生成 K 个候选视角：

```text
candidate_i = x, y, z, yaw, pitch, path_cost, expected_gain, tracking_risk
```

策略只选择：

```text
action = argmax candidate_i
```

这通常比直接回归连续坐标更稳。

### 5.3 第三版连续 5D action

成熟后再做：

```text
action = delta_x, delta_y, delta_z, delta_yaw, delta_pitch
```

这对应 GenNBV 的方向。

## 6. Reward 设计

训练 reward：

```text
r =
  + 1.00 * 新增覆盖面积
  + 0.70 * 新增高质量覆盖
  + 0.50 * 低置信区域改善
  + 0.30 * 回环/重叠奖励
  - 0.05 * 路径长度
  - 0.02 * 大幅旋转/俯仰
  - 0.20 * 重复扫描
  - 1.00 * SLAM跟踪风险
  - 5.00 * 碰撞
  - 2.00 * 越界
```

第一版没有真实 3DGS confidence 时，可以这样近似扫描质量：

```text
quality = visible
        * cos(view_angle)
        * distance_score
        * overlap_score
```

SLAM 跟踪风险可用：

```text
低特征数
低纹理
低关键帧重叠
快速旋转
距离墙太近
历史上曾丢跟踪的区域
```

## 7. 人工轨迹如何变成训练标签

给定人工位姿：

```text
p_0, p_1, ..., p_T
```

不要每一帧都作为动作。人工扫描会有抖动，要按 0.5-2 秒切成决策段。

### 7.1 离散动作标签

```python
delta = pose[t + k] - pose[t]
label = nearest_discrete_action(delta)
```

### 7.2 候选视角标签

每一时刻生成 K 个候选视角，把最接近人类未来位置的候选视角作为标签：

```python
label = argmin_i distance(candidate_i, human_pose[t + horizon])
```

### 7.3 重要片段过采样

```text
门口过渡：4x
低纹理走廊/白墙：4x
丢跟踪恢复：5x
回环/重新进入：3x
普通区域：1x
```

## 8. 训练流程

### Stage A：baseline

先实现：

```text
random
frontier
greedy coverage NBV
greedy quality NBV
human replay
```

### Stage B：行为克隆 BC

训练：

```text
policy(obs) -> human_action
loss = cross_entropy(policy(obs), label)
```

指标：

```text
top-1 action accuracy
top-3 candidate accuracy
rollout coverage
和人工轨迹的距离
```

### Stage C：GAIL，可选

如果人工示范质量高，可以加：

```text
discriminator(obs, action) -> human-like score
reward += lambda * human_like_score
```

建议 BC 跑通后再做 GAIL。

### Stage D：PufferLib PPO 微调

从 BC 权重初始化，再用 reward 微调：

```text
reward = coverage + quality + confidence - tracking_risk - cost
```

4060 Ti 上可以先跑小规模：

```text
num_envs: 64
episode_steps: 200
map: 128 x 128
local crop: 64 x 64
total_timesteps: 1e6 - 5e6
```

稳定后：

```text
num_envs: 512+
episode_steps: 300-500
total_timesteps: 3e7+
```

## 9. 和当前 PufferLib drone 的关系

当前路径：

```text
/home/slam/puffer_drone/drone
```

现状：

- `env/drone.h` 里有 `DroneEnv` 和 `TaskDef`。
- 现在已有 `hover` 和 `race` 两个任务。
- RTX 4060 Ti 上 GPU smoke 已跑通并生成 checkpoint。

建议：

第一阶段不要直接改 `puffer_drone` 的 C 环境。先新建一个 Python/Gymnasium 环境：

```text
/home/slam/indoor_scan_learning/
  data/
  scripts/
    build_scene_index.py
    poses_to_actions.py
    pointcloud_to_grid.py
    replay_human_scan.py
  indoor_scan_env/
    grid_env.py
    raycast.py
    rewards.py
    baselines.py
  train/
    train_bc.py
    train_ppo_puffer.py
  configs/
    env_grid_v0.yaml
```

原因：

- 快速 debug。
- 方便可视化 coverage/reward。
- 不破坏当前已经能跑的 drone 环境。

等扫描环境和 reward 稳定后，再考虑把 raycast/step 搬到 C/Puffer 高性能环境。

最终连接方式：

```text
scan policy 输出 waypoint
    -> local planner 生成路径
    -> puffer_drone hover/waypoint controller 跟踪
```

## 10. 第一阶段 MVP 实验

数据：

```text
5-10 个室内空间
每个空间有人工扫描位姿 + 最终点云/mesh
```

地图：

```text
2D/2.5D occupancy grid
resolution = 0.20m
global = 128 x 128
local = 64 x 64
```

评估方法：

```text
训练场景：70%
验证场景：10%
测试场景：20%
```

比较方法：

```text
random
frontier
greedy NBV
human replay
BC
BC + PPO
```

成功标准：

```text
BC + PPO final coverage >= frontier + 10%
BC + PPO coverage AUC > frontier
路径长度 <= 人工路径 1.2x，达到相同覆盖率
碰撞率 = 0
tracking-risk 次数低于 frontier
测试房间不崩
```

## 11. 评价指标

基础指标：

```text
final coverage %
coverage AUC
达到 80% coverage 所需步数
路径长度
重复扫描比例
碰撞次数
tracking-risk 次数
```

SLAM 指标：

```text
丢跟踪次数
重定位次数
关键帧 overlap
特征点数量
inlier 数量
reprojection error
```

重建指标：

```text
点云完整度
Chamfer distance
depth RMSE
3DGS confidence remaining
PSNR / SSIM / LPIPS，如果有 GT view
```

## 12. 数据审计清单

正式开工前先查：

```text
是否有 timestamped poses？
pose 是否是 metric scale？
相机内参/FOV 是否知道？
最终点云/mesh 是否和 pose 对齐？
是否有 RGB-D 帧？
是否有 SLAM tracking log？
是否能定位丢跟踪片段？
是否有多个相似室内空间？
人工扫描路径是否连续？
```

如果只有点云和轨迹，MVP 可以做。

如果没有轨迹，不能直接学人工经验，需要先恢复轨迹或重新采集。

## 12.5 第一周最小文件和输出格式

第一周不要先写训练代码，先把一个场景跑通成可回放数据。建议最小目录：

```text
/home/slam/indoor_scan_learning/
  data/
    scene_index.json
    processed/
      scene_0001/
        grid_2d.npz
        poses_normalized.csv
        actions_discrete.csv
        coverage_replay.npz
  outputs/
    scene_0001_replay.mp4
    scene_0001_metrics.json
```

`scene_index.json`：

```json
{
  "scenes": [
    {
      "scene_id": "scene_0001",
      "raw_root": "/path/to/raw/scene_0001",
      "pose_file": "/path/to/raw/scene_0001/poses.csv",
      "map_file": "/path/to/raw/scene_0001/final_map.ply",
      "intrinsics_file": "/path/to/raw/scene_0001/intrinsics.json",
      "split": "train"
    }
  ]
}
```

`actions_discrete.csv`：

```text
t0,t1,x,y,z,yaw,pitch,action_id,action_name,segment_type
0.0,1.0,0.0,0.0,1.2,0.0,0.0,0,forward,ordinary
1.0,2.0,0.4,0.0,1.2,0.1,0.0,6,yaw_left,doorway
```

`scene_0001_metrics.json`：

```json
{
  "scene_id": "scene_0001",
  "num_pose_samples": 1200,
  "num_decision_steps": 180,
  "final_coverage": 0.76,
  "coverage_auc": 0.51,
  "path_length_m": 42.8,
  "repeat_scan_ratio": 0.18,
  "collision_count": 0,
  "tracking_risk_count": 7
}
```

第一周验收只看三件事：

```text
1. 人工轨迹能在 grid 上回放。
2. ray casting 后 coverage 曲线单调增加。
3. 能从人工轨迹导出离散 action label。
```

这三件事不通，后面的 BC/PPO 都没有意义。

## 12.6 主要风险和应对

| 风险 | 表现 | 应对 |
|---|---|---|
| 没有可靠位姿 | 人工经验无法转 action label | 先用 SLAM/ICP 恢复轨迹，或重新采集带位姿日志的数据 |
| 点云和位姿坐标不对齐 | ray casting coverage 不合理 | 做坐标系标定，回放时可视化相机 frustum 和点云 |
| 人工动作太抖 | label 噪声大，BC 学不到 | 按 0.5-2 秒切段，轨迹平滑，只标高层动作 |
| reward 被刷分 | 策略反复扫近处或乱转 | 加 repeat penalty、路径成本、视角变化成本 |
| frontier baseline 太强 | 学习方法没有优势 | 增加 tracking-risk、低质量补扫、门口/白墙困难集 |
| PPO 从零不稳定 | coverage 不涨或崩 | 必须先 BC 初始化，再 PPO 微调 |
| Python env 太慢 | PufferLib 并行效率上不去 | 先 NumPy/Numba 优化 raycast，稳定后再 C/CUDA |
| 仿真和真实差距大 | 真实扫描不按预期 | 只把策略作为 waypoint 建议，保留安全 planner 和人工接管 |

## 13. 里程碑

### Week 1：数据审计 + 人工轨迹回放

产物：

```text
scene_index.json
poses_to_actions.py
pointcloud_to_grid.py
replay_human_scan.py
```

验收：

```text
能回放一个人工扫描
ray casting 下 coverage 随时间增加
能输出人工 replay 的 coverage 曲线
```

### Week 2：环境 + baseline

产物：

```text
IndoorScanGridEnv
random/frontier/greedy NBV baseline
5 个场景的指标表
```

验收：

```text
frontier 明显优于 random
human replay 指标可计算
```

### Week 3：行为克隆

产物：

```text
人工轨迹 action label
BC policy
BC rollout 结果
```

验收：

```text
BC action accuracy 高于随机
BC rollout 至少接近 frontier
```

### Week 4：PufferLib PPO

产物：

```text
PufferLib wrapper
BC 初始化 PPO
4060 Ti 上训练日志和 checkpoint
```

验收：

```text
PPO 比 BC 提升 coverage AUC 或降低 tracking-risk
```

### Week 5-6：质量/SLAM 风险 reward

产物：

```text
view-angle/distance quality map
tracking-risk penalty
门口/走廊/白墙测试集
```

验收：

```text
比 frontier 少丢跟踪风险
更愿意补扫低质量区域
```

## 14. 后续 3DGS 版本

等 MVP 跑通后，升级到 ActiveGS 风格：

```text
coarse voxel map：未知区域 + 避障
3DGS confidence map：低质量/低置信区域
```

reward 加：

```text
低 confidence 区域减少
新 view 对 PSNR/深度误差的改善
高不确定区域补扫
```

这时你的工作可以和 3DGS-SLAM / ActiveGS 结合起来。

## 15. 研究定位

已有工作已经做过：

```text
RL for NBV
Active SLAM
GAIL for camera view planning
3DGS active reconstruction
```

你的差异点应该放在：

```text
真实人工室内扫描轨迹
+ 困难场景人类经验
+ SLAM跟踪风险/重建质量 reward
+ BC/GAIL + PPO
+ 最终接无人机/移动扫描平台
```

可以写成：

> 我们从真实人工室内扫描示范中学习扫描策略，并通过 SLAM/重建质量感知 reward 进行强化学习微调。相比 frontier/NBV，模型能学习人类在门口、走廊、低纹理区域和补扫场景中的经验；相比纯 RL，示范数据提供了更稳定的初始化和更好的困难场景行为。

## 16. 最后建议

第一步不要碰无人机控制，也不要一开始做 3DGS。先做：

```text
人工轨迹回放
2D/2.5D 扫描环境
frontier baseline
BC imitation
PufferLib PPO 微调
```

这个跑通后，再接：

```text
3D voxel
SLAM risk
3DGS confidence
无人机 waypoint controller
```

这条路线工程上可控，也更容易形成论文/项目结果。
