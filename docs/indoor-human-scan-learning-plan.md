# Human-Guided Indoor Scan Learning Plan

Date: 2026-06-15

## 1. Goal

Build a learnable indoor scanning decision system that uses human scanning demonstrations as expert experience, then improves the policy with reconstruction/SLAM quality rewards. The target is not direct motor-control learning at the beginning. The target is a high-level active scanning policy:

```text
current map state + current pose + reconstruction quality
    -> next scan waypoint / camera orientation / stop decision
```

The learned policy can later drive a drone through a waypoint controller. The existing `puffer_drone` environment is useful for the drone dynamics/control layer, but the first system should be a separate scanning-decision environment.

## 2. Literature Read Notes

### Active SLAM survey

Source: Julio A. Placed et al., "A Survey on Active Simultaneous Localization and Mapping", IEEE T-RO 2023, arXiv:2207.00254.  
Link: https://arxiv.org/abs/2207.00254

Key points:

- Active SLAM is motion planning/control for building an accurate and complete map, not just obstacle-free exploration.
- The survey frames a modular pipeline: generate candidate actions, select the best action, execute it.
- It covers classical modular planning, belief-space planning, deep RL, multi-robot active SLAM, and newer active spatial perception directions.

Implication for us:

- Do not build one opaque end-to-end system first. Use a modular pipeline:

```text
candidate view generation -> view utility scoring -> path execution -> map update
```

- Our learned policy should initially replace or improve the view scoring/action selection module, while keeping mapping and collision checks explicit.

### NBV taxonomy

Source: Bashar Alsadik et al., "A structured review and taxonomy of next-best-view strategies for 3D reconstruction", ISPRS Open Journal of Photogrammetry and Remote Sensing, 2025.  
Link: https://research.utwente.nl/en/publications/a-structured-review-and-taxonomy-of-next-best-view-strategies-for/

Key points:

- Next-best-view methods are grouped into rule-based, uncertainty-based, sampling-based, learning-based, and prediction-based strategies.
- The review explicitly identifies learning-based and uncertainty/prediction-based NBV as current directions.

Implication for us:

- The project should include strong non-learning baselines: frontier, information gain, coverage-gain NBV, and lawnmower/circular paths.
- The learned policy should be evaluated against these baselines, not only against random.

### Scan-RL

Source: Daryl Peralta et al., "Next-Best View Policy for 3D Reconstruction", ECCV Workshops 2020, arXiv:2008.12664.  
Links: https://arxiv.org/abs/2008.12664, https://github.com/darylperalta/ScanRL

Key points:

- Frames drone 3D reconstruction as an RL NBV problem.
- Uses Houses3K for 3D house models.
- Learns a single NBV policy that can scan unseen houses.
- Shows fewer steps and shorter distance than circular path baselines.

Implication for us:

- Use a high-level action space for scanning viewpoints rather than low-level thrust/attitude control.
- Track both reconstruction completeness and motion cost.
- Use house/room-level train/test splits to measure generalization.

### GenNBV

Source: Xiao Chen et al., "GenNBV: Generalizable Next-Best-View Policy for Active 3D Reconstruction", CVPR 2024, arXiv:2402.16174.  
Links: https://arxiv.org/abs/2402.16174, https://openaccess.thecvf.com/content/CVPR2024/papers/Chen_GenNBV_Generalizable_Next-Best-View_Policy_for_Active_3D_Reconstruction_CVPR_2024_paper.pdf

Key points:

- RL-based NBV policy for active 3D reconstruction.
- Extends limited NBV actions to a 5D free-space action space.
- Uses multi-source state embedding: geometric, semantic, and action representations.
- Evaluates on Houses3K and OmniObject3D with coverage ratio and AUC.

Implication for us:

- First MVP can use discrete moves, but the research-grade version should move toward waypoint actions:

```text
action = (x, y, z, yaw, pitch)
```

- The state should combine geometry, action history, and optionally semantic/room-layout features.
- Use coverage AUC, not only final coverage, because efficient early coverage matters.

### GAIL-SLAM indoor active exploration

Source: Xu-Yang Dai et al., "Camera view planning based on generative adversarial imitation learning in indoor active exploration", Applied Soft Computing 2022.  
Links: https://dl.acm.org/doi/10.1016/j.asoc.2022.109621, https://www.researchgate.net/publication/363551023_Camera_view_planning_based_on_generative_adversarial_imitation_learning_in_indoor_active_exploration

Key points:

- Targets unknown indoor exploration with RGB-D and feature-based vSLAM.
- Low-texture corridors and white walls cause tracking failures.
- Modifies ORB-SLAM2 to build a three-channel navigation map containing obstacles and explored regions.
- Collects human view-planning demonstrations.
- Uses GAIL to train camera view planning.
- Reported large gains in coverage and effective steps before tracking failure.

Implication for us:

- Human scanning experience is a valid data source, not a side detail.
- The first human-learned action can be camera/viewpoint planning, not full robot/drone motion.
- Use map channels such as obstacle, explored, and tracking-risk/feature-quality.

### Help Me Through

Source: Kanwal Naveed et al., "Help Me Through: Imitation Learning Based Active View Planning to Avoid SLAM Tracking Failures", IEEE T-RO 2025.  
Link: https://pure.kaist.ac.kr/en/publications/help-me-through-imitation-learning-based-active-view-planning-to-/

Key points:

- Visual SLAM tracking degrades when camera views are not adjusted away from low-texture areas.
- Pure deep RL struggles in transition scenarios such as entering/exiting rooms, texture-less walls, and lobbies.
- Human-supervised RL/imitation learning substantially improves active view planning.
- They report around 50 hours supervised training, or around 20 hours supervised plus around 45 hours unsupervised fine-tuning.
- They release a human-supervised dataset for difficult transition scenarios.

Implication for us:

- The most valuable human data is not ordinary straight-line scanning. It is difficult segments:

```text
doorways, corridors, white walls, glass/reflective surfaces, corners, loop closure, re-entry, room transitions
```

- Pure RL is likely to fail in these cases without demonstration or intervention data.
- We should explicitly tag and oversample transition/failure-prone segments.

### Active Neural SLAM

Source: Devendra Singh Chaplot et al., "Learning to Explore using Active Neural SLAM", ICLR 2020, arXiv:2004.05155.  
Links: https://arxiv.org/abs/2004.05155, https://devendrachaplot.github.io/projects/Neural-SLAM

Key points:

- Modular hierarchy: Neural SLAM module, Global policy, Local policy.
- The global policy outputs long-term goals; an analytic planner converts them to short-term goals.
- Local policy handles low-level navigation.
- Global reward is increase in explored area.
- Local policy can be trained by imitation learning.

Implication for us:

- Use hierarchy:

```text
global scan policy -> waypoint/frontier target
local planner/controller -> safe path to waypoint
drone controller -> follows path
```

- The learned policy should not be responsible for every low-level control detail.

### Indoor mapping with deep RL and supervised map prediction

Source: Elchanan Zwecher et al., "Integrating Deep Reinforcement and Supervised Learning to Expedite Indoor Mapping", ICRA 2022, arXiv:2109.08490.  
Link: https://arxiv.org/abs/2109.08490

Key points:

- Indoor mapping can benefit from learned structural priors.
- Combines deep RL motion planning with a supervised map predictor.
- Reports mapping duration improvements versus frontier-based motion planning.

Implication for us:

- Add a learned room-completion/map-prediction module later:

```text
partial map -> likely hidden rooms/walls/frontiers
```

- This is useful for corridors and repeated indoor layouts.

### Learning-based methods for adaptive informative path planning

Source: Marija Popovic et al., "Learning-based Methods for Adaptive Informative Path Planning", arXiv:2404.06940.  
Links: https://arxiv.org/abs/2404.06940, https://dmar-bonn.github.io/aipp-survey/

Key points:

- Surveys learning methods for adaptive informative path planning.
- Covers RL, imitation learning, and learning to predict information gain.
- Notes that IL is useful when expert trajectories are available, but generalization and data quality are key risks.

Implication for us:

- Our system should be framed as adaptive informative path planning for indoor reconstruction.
- The policy should predict information gain/quality gain, not just navigate.

### ActiveGS

Source: Liren Jin et al., "ActiveGS: Active Scene Reconstruction Using Gaussian Splatting", IEEE RA-L 2025, arXiv:2412.17769.  
Links: https://arxiv.org/abs/2412.17769, https://github.com/dmar-bonn/active-gs

Key points:

- Combines a Gaussian Splatting map with a coarse voxel map.
- Uses voxel map for unexplored regions and collision-aware path planning.
- Uses Gaussian confidence modeling to identify under-reconstructed areas.
- Candidate view utility combines exploration of unknown voxels and exploitation of low-confidence GS areas.
- Demonstrates real-world UAV applicability.

Implication for us:

- For a 3DGS version, maintain two maps:

```text
coarse occupancy/voxel map -> safety and unexplored areas
3DGS confidence map -> under-reconstructed areas
```

- Reward should include both new coverage and reduced low-confidence reconstruction.

### AG-SLAM / Multimodal active mapping with Fisher information

Source: Wen Jiang et al., "AG-SLAM: Active Gaussian Splatting SLAM", arXiv:2410.17422 earlier version; later "Multimodal LLM Guided Exploration and Active Mapping using Fisher Information", ICCV 2025.  
Links: https://arxiv.org/html/2410.17422v1, https://arxiv.org/abs/2410.17422

Key points:

- 3DGS active mapping should consider localization uncertainty, not only coverage.
- Uses Fisher information / Cramer-Rao reasoning to balance map information gain and localization error cost.
- Evaluates on Gibson and Habitat-Matterport 3D.

Implication for us:

- Do not reward the policy for going to visually bad, low-feature areas just because they are unexplored.
- Include a localization-risk penalty:

```text
reward -= tracking_risk(view, path)
```

- For a practical MVP, approximate this with feature count, texture score, overlap with previous keyframes, IMU/pose uncertainty, or SLAM inlier count.

## 3. Proposed System

The system should be called something like `HumanScanRL`:

```text
human scan demonstrations
    -> trajectory/action extraction
    -> scan-decision environment
    -> behavior cloning / GAIL pretraining
    -> PufferLib PPO fine-tuning
    -> evaluation in held-out indoor spaces
    -> waypoint interface for drone/robot
```

The key design choice is to separate three layers:

```text
Layer 1: scan decision
    What area/view should be scanned next?

Layer 2: local navigation
    How do we safely get to that waypoint?

Layer 3: flight/control
    How does the drone track the path?
```

The first paper-worthy contribution should focus on Layer 1. Layers 2 and 3 can initially use existing planners/controllers.

## 4. Data Schema

Each human scan becomes one episode:

```text
dataset/
  scene_0001/
    manifest.json
    frames/
      000000_rgb.png
      000000_depth.png
      ...
    poses.csv
    intrinsics.json
    final_map.ply
    final_mesh.obj                  # optional
    final_3dgs/                     # optional
    slam_log.json
    quality/
      coverage_grid.npz             # optional cached target map
      surface_quality.npz           # optional cached quality map
    annotations.json                # optional failure/transition labels
```

`manifest.json`:

```json
{
  "scene_id": "scene_0001",
  "scanner": "handheld_rgbd_or_drone",
  "sensor": {
    "rgb": true,
    "depth": true,
    "lidar": false,
    "imu": true
  },
  "coordinate_frame": "world",
  "has_metric_scale": true,
  "room_type": "office",
  "operator": "human_01"
}
```

`poses.csv`:

```text
timestamp,x,y,z,qx,qy,qz,qw,tracking_state
0.000,0.0,0.0,1.2,0,0,0,1,OK
0.033,0.01,0.0,1.2,0,0,0.003,0.999,OK
```

`slam_log.json` should store whatever the scanning stack can provide:

```json
{
  "frame_stats": [
    {
      "timestamp": 0.0,
      "num_features": 512,
      "num_tracked_features": 420,
      "tracking_state": "OK",
      "reprojection_error": 0.7,
      "blur_score": 0.12
    }
  ],
  "failures": [
    {"start": 51.2, "end": 55.7, "reason": "low_texture_corridor"}
  ]
}
```

Minimum data needed for MVP:

- Metric trajectory poses.
- A final point cloud/mesh or occupancy map.
- Camera intrinsics and approximate FOV.
- Human path timestamps.

Nice-to-have data:

- RGB-D frames.
- SLAM feature/inlier counts.
- Failure/relocalization logs.
- Operator control input.
- Final reconstruction quality map.

## 5. Environment Definition

### MVP environment: `IndoorScanGridEnv`

Use a 2D/2.5D top-down grid first. It is enough to prove whether human demonstrations improve scan decisions.

Grid resolution:

```text
cell_size = 0.20 m
height bands = [floor, mid, upper] or a single 2D occupancy layer for v0
```

State channels:

```text
0 occupied
1 free
2 unknown
3 explored
4 frontier
5 low_quality_or_low_confidence
6 revisit_count
7 current_agent_position
8 current_agent_heading
9 human_prior_heatmap          # optional
10 tracking_risk               # optional
```

Observation:

```python
obs = {
    "local_map": float32[C, H_local, W_local],
    "global_downsample": float32[C, H_global, W_global],
    "pose": float32[6],          # x, y, z, yaw, pitch, remaining_budget
    "history": float32[K, 5]     # last K actions or waypoints
}
```

For PufferLib v0, flatten this into one tensor:

```text
obs = concat(local_map.flatten(), global_map.flatten(), pose, history)
```

### Episode reset

```python
def reset(scene_id=None):
    scene = sample_train_scene()
    pose = scene.human_start_pose or random_valid_pose()
    scan_state = empty_coverage_map()
    return observe()
```

### Step

```python
def step(action):
    candidate_pose = apply_action(current_pose, action)
    collision = collision_check(candidate_pose)
    if not collision:
        current_pose = candidate_pose
        visible_surfaces = raycast(camera_model, current_pose, scene_map)
        update_coverage(visible_surfaces)
        update_quality(visible_surfaces, view_angle, distance)
    reward = compute_reward()
    done = coverage > target or budget_exhausted or collision_limit
    return observe(), reward, done, info
```

## 6. Action Space

### v0 discrete action space

Use discrete high-level actions, not motor control:

```text
0 forward 0.5 m
1 backward 0.5 m
2 left 0.5 m
3 right 0.5 m
4 up 0.3 m
5 down 0.3 m
6 yaw left 15 deg
7 yaw right 15 deg
8 pitch up 10 deg
9 pitch down 10 deg
10 look at nearest frontier
11 look at lowest-quality visible region
12 stop
```

This is easy to learn and easy to label from human trajectories.

### v1 candidate viewpoint action space

Generate K candidate viewpoints with a conventional planner, then let the policy choose:

```text
action in {0 ... K-1}
candidate_i = (x, y, z, yaw, pitch, path_cost, expected_gain, tracking_risk)
```

This is often more stable than directly regressing continuous waypoints.

### v2 continuous 5D action space

After v0/v1 works:

```text
action = delta_x, delta_y, delta_z, delta_yaw, delta_pitch
```

This follows the GenNBV direction but should not be the first implementation.

## 7. Reward Function

Use shaped reward for training, but report unshaped metrics for evaluation.

Recommended reward:

```text
r_t =
  + 1.00 * delta_surface_coverage
  + 0.70 * delta_high_quality_coverage
  + 0.50 * delta_low_confidence_reduction
  + 0.30 * loop_closure_or_overlap_bonus
  - 0.05 * path_length
  - 0.02 * yaw_pitch_motion
  - 0.20 * repeat_view_penalty
  - 1.00 * tracking_risk
  - 5.00 * collision
  - 2.00 * out_of_bounds
```

Definitions:

- `delta_surface_coverage`: newly observed surface area or occupied voxel faces.
- `delta_high_quality_coverage`: newly observed surface with acceptable distance/view angle.
- `delta_low_confidence_reduction`: decrease in GS/mesh/point uncertainty.
- `loop_closure_or_overlap_bonus`: enough overlap with previous keyframes, useful for SLAM.
- `tracking_risk`: low features, low texture, excessive speed/rotation, low overlap, narrow transition, high pose covariance.
- `repeat_view_penalty`: visible area already covered with good quality.

MVP approximation:

```text
quality(surface, view) =
    visible
    * clamp(cos(view_angle), 0, 1)
    * exp(-abs(distance - ideal_distance))
```

For real SLAM logs:

```text
tracking_risk =
    w1 * low_feature_count
  + w2 * high_reprojection_error
  + w3 * low_keyframe_overlap
  + w4 * fast_rotation
  + w5 * known_failure_zone
```

For 3DGS:

```text
delta_low_confidence_reduction =
    mean(confidence_before[visible_pixels] - confidence_after[visible_pixels])
```

## 8. Human Demonstration Extraction

Given human pose sequence:

```text
p_0, p_1, ..., p_T
```

Create labels in one of two ways.

### Discrete action label

For each interval:

```python
delta = pose[t + k] - pose[t]
label = nearest_discrete_action(delta)
```

Use temporal stride:

```text
k = 0.5s to 2.0s
```

Do not label every frame. Human scanning is slow and jittery. Segment it into meaningful decisions.

### Candidate viewpoint label

At each time, generate K candidate views. Label the candidate closest to the human future pose:

```python
label = argmin_i distance(candidate_i, human_pose[t + horizon])
```

This works better for Puffer/RL later because the same candidate generator can be used in RL.

### Demonstration weighting

Oversample important segments:

```text
doorway transitions: 4x
tracking failure recovery: 5x
low-texture corridors/walls: 4x
loop closure: 3x
ordinary scanning: 1x
```

## 9. Training Pipeline

### Stage A: baselines

Implement before learning:

- Random.
- Frontier-based exploration.
- Greedy coverage NBV.
- Greedy quality NBV.
- Human replay.

These are needed to prove the learning system matters.

### Stage B: behavior cloning

Train:

```text
policy(obs) -> action_label
loss = cross_entropy(policy(obs), human_action)
```

For candidate-view policy:

```text
policy(obs, candidates) -> candidate_index
```

Metrics:

- Top-1 action accuracy.
- Top-3 candidate accuracy.
- Human trajectory imitation distance.
- Open-loop rollout coverage.

### Stage C: GAIL or discriminator reward

Optional but useful if human demos are good and reward is hard:

```text
discriminator(obs, action) -> human-like score
policy reward += lambda * D_score
```

Use this after BC, not from scratch.

### Stage D: PPO fine-tuning with PufferLib

Initialize policy from BC. Fine-tune in the scan environment:

```text
reward = coverage + quality + confidence + tracking - cost
```

PufferLib is useful here because many indoor scenes and many rollout workers are needed.

Start small:

```text
num_envs: 64
episode_steps: 200
map size: 128 x 128
local crop: 64 x 64
total timesteps: 1e6 to 5e6
```

Then scale:

```text
num_envs: 512+
episode_steps: 300-500
total timesteps: 3e7+
```

### Stage E: human-in-the-loop fine-tuning

Follow the lesson from Help Me Through:

- Run policy in hard scenes.
- Human intervenes only when policy is about to fail.
- Save intervention segments.
- Add to demo set.
- Re-run BC + PPO.

## 10. Integration With Current PufferLib Drone Work

Current repo:

```text
/home/slam/puffer_drone/drone
```

Current environment facts:

- `env/drone.h` defines `DroneEnv` and a `TaskDef` interface.
- Current tasks are `TASK_HOVER` and `TASK_RACE`.
- `config/drone.ini` already supports PufferLib training with GPU.
- GPU smoke on RTX 4060 Ti has already generated checkpoints.

Recommended integration:

### Phase 1: new Python/Gymnasium environment outside the C drone env

Create:

```text
/home/slam/indoor_scan_learning/
  data/
  scripts/
    build_scene_index.py
    poses_to_actions.py
    pointcloud_to_grid.py
    replay_human_scan.py
  indoor_scan_env/
    __init__.py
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

Reason:

- Faster to debug.
- Easier to inspect maps and rewards.
- Avoids destabilizing the existing C drone environment.

### Phase 2: PufferLib vectorization

Wrap `IndoorScanGridEnv` with PufferLib for parallel PPO. If Python is too slow, vectorize ray casting with NumPy/Numba first.

### Phase 3: C/Puffer high-throughput env

Only after the reward and action space are stable, port the expensive step/raycast code to C or CUDA.

### Phase 4: connect to drone controller

The learned scan policy outputs waypoints:

```text
scan_policy -> waypoint pose -> local planner -> drone hover controller
```

The existing `puffer_drone` hover controller can be used as the low-level tracking controller once waypoint tracking is exposed.

## 11. First MVP Experiment

### Data

Use 5-10 indoor spaces if available.

If current data is not clean enough:

- Use existing reconstructed point clouds/meshes.
- Synthesize start poses and human-like trajectories from the recorded operator poses.
- Add public indoor scenes later: Gibson, Habitat-Matterport3D, Replica.

### Map

```text
2D grid resolution: 0.20 m
local crop: 64 x 64 cells
global map: 128 x 128 cells
camera FOV: 90 deg horizontal, 60 deg vertical
max range: 3-5 m
episode max: 300 decisions
```

### Actions

Use the v0 discrete action space with 13 actions.

### Reward weights

Start with:

```text
coverage: 1.0
quality: 0.5
repeat: -0.2
path_length: -0.05
yaw_pitch: -0.02
tracking_risk: -1.0
collision: -5.0
```

### Baselines

```text
random
frontier
greedy coverage NBV
human replay
BC policy
BC + PPO policy
```

### Success criteria for MVP

MVP is useful if:

```text
BC + PPO final coverage >= frontier coverage + 10%
BC + PPO path length <= 1.2x human path length at same coverage
collision rate = 0 in grid simulation
tracking-risk events <= frontier baseline
held-out rooms show no collapse
```

If this fails:

- The reward is probably not aligned.
- The action space may be too coarse.
- The human labels may be noisy or too frame-level.

## 12. Evaluation Metrics

Report:

```text
final coverage %
coverage AUC
path length
time/steps to 80% coverage
repeat scan ratio
collision count
tracking-risk count
SLAM failure count
relocalization count
mean view quality
low-confidence area remaining
```

For 3DGS/reconstruction:

```text
PSNR / SSIM / LPIPS if ground-truth renderings exist
depth MAE / RMSE
Chamfer distance if ground-truth mesh exists
point density / completeness
3DGS confidence remaining
```

For human comparison:

```text
same coverage with shorter path
same path budget with higher coverage
fewer failure-prone views
better low-quality area reduction
```

## 13. Practical Data Audit Checklist

Before implementation, check each current scan dataset:

- Do we have timestamped poses?
- Are poses metric scale?
- Are camera intrinsics known?
- Is the final point cloud/mesh aligned to poses?
- Do we know scanner FOV/range?
- Are tracking failures logged?
- Are RGB-D frames available?
- Is operator path continuous?
- Are there multiple scans of similar indoor spaces?

If only final point cloud and path exist, MVP is still possible.

If there are no poses, we cannot learn human scan decisions directly. We must reconstruct trajectory first or collect new scans with pose logging.

## 13.5 Week-1 Minimal Files and Outputs

Do not start with training code. First convert one scene into replayable scan-decision data.

Recommended minimal tree:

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

`scene_index.json`:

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

`actions_discrete.csv`:

```text
t0,t1,x,y,z,yaw,pitch,action_id,action_name,segment_type
0.0,1.0,0.0,0.0,1.2,0.0,0.0,0,forward,ordinary
1.0,2.0,0.4,0.0,1.2,0.1,0.0,6,yaw_left,doorway
```

`scene_0001_metrics.json`:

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

Week-1 exit criteria:

```text
1. Human trajectory can be replayed on the grid.
2. Ray casting produces a monotonically increasing coverage curve.
3. Human trajectory can be converted into discrete action labels.
```

If these three do not work, BC/PPO training is premature.

## 13.6 Major Risks and Mitigations

| Risk | Symptom | Mitigation |
|---|---|---|
| No reliable poses | Human experience cannot become action labels | Recover trajectory with SLAM/ICP or collect new logs with poses |
| Map and poses are misaligned | Ray-cast coverage is nonsensical | Visualize camera frustums over point cloud; fix coordinate transform |
| Human motion is jittery | BC labels are noisy | Smooth trajectories; segment into 0.5-2.0 s high-level decisions |
| Reward hacking | Policy spins or repeatedly scans nearby cells | Add repeat, path-length, and rotation penalties |
| Frontier baseline is too strong | Learned policy has no clear gain | Add tracking-risk, low-quality rescan, and hard transition scenarios |
| PPO from scratch is unstable | Coverage does not improve | Use BC initialization before PPO |
| Python env is too slow | PufferLib rollout speed is poor | Optimize ray casting with NumPy/Numba, then port stable code to C/CUDA |
| Sim-to-real gap | Real scans fail despite simulation metrics | Use policy as waypoint recommendation; keep safety planner and human override |

## 14. Implementation Milestones

### Week 1: data audit and replay

Deliverables:

- `scene_index.json`
- `poses_to_actions.py`
- `replay_human_scan.py`
- Visual replay: human path over occupancy/coverage map

Exit criteria:

- One human scan can be replayed.
- Coverage increases over time under ray casting.

### Week 2: environment v0 and baselines

Deliverables:

- `IndoorScanGridEnv`
- Random/frontier/greedy NBV baselines
- Metrics report for 5 scenes

Exit criteria:

- Frontier beats random.
- Human replay metrics are computable.

### Week 3: behavior cloning

Deliverables:

- Action extraction from human trajectory.
- BC policy training.
- BC rollout evaluation.

Exit criteria:

- BC action accuracy is meaningfully above random.
- BC rollout beats random and approaches frontier/human on training rooms.

### Week 4: PufferLib PPO fine-tuning

Deliverables:

- PufferLib-compatible environment wrapper.
- BC initialization.
- PPO fine-tuning run on RTX 4060 Ti.

Exit criteria:

- PPO improves coverage AUC or failure metrics beyond BC.
- Checkpoints and logs are saved.

### Week 5-6: 3D quality and SLAM-risk reward

Deliverables:

- Quality map based on view angle/distance or SLAM feature logs.
- Tracking-risk penalty.
- Hard-scene evaluation: corridors, doorways, low-texture walls.

Exit criteria:

- Learned policy reduces risk events versus frontier.

### Later: 3DGS/ActiveGS-style version

Deliverables:

- Coarse voxel map.
- 3DGS confidence rendering or proxy confidence map.
- Reward for reducing low-confidence reconstruction.

Exit criteria:

- Policy targets under-reconstructed areas, not just unknown space.

## 15. Research Positioning

A clean paper/research claim could be:

> We learn indoor scanning policies from real human scanning demonstrations and refine them with SLAM/reconstruction-aware rewards. Unlike pure frontier/NBV methods, the policy captures human transition and recovery behavior in low-texture and room-transition regions. Unlike pure RL methods, demonstrations provide a stable prior for hard indoor scanning scenarios.

The strongest novelty is not "RL for NBV" by itself. Scan-RL and GenNBV already cover that. The stronger angle is:

```text
real human scanning demonstrations
+ indoor SLAM failure/quality-aware rewards
+ reconstruction/3DGS confidence feedback
+ drone/handheld scan transfer
```

## 16. Immediate Next Commands

Once data location is known:

```bash
python scripts/build_scene_index.py --root /path/to/scans --out data/scene_index.json
python scripts/pointcloud_to_grid.py --scene scene_0001 --resolution 0.20
python scripts/replay_human_scan.py --scene scene_0001 --out outputs/replay_scene_0001.mp4
python train/train_bc.py --config configs/env_grid_v0.yaml
python train/train_ppo_puffer.py --config configs/env_grid_v0.yaml --init checkpoints/bc.pt
```

## 17. Bottom Line

This is feasible and literature-supported. The safest route is:

```text
2D/2.5D scan-decision MVP
    -> behavior cloning from human trajectories
    -> PPO fine-tuning with coverage/quality/tracking rewards
    -> 3D voxel + 3DGS confidence
    -> waypoint interface to drone controller
```

Do not start from low-level drone control. Start from human-like next-view/next-waypoint decisions, then connect those decisions to the drone after the policy is demonstrably better than frontier/NBV baselines.
