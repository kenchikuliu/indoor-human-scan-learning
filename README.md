# Indoor Human Scan Learning

This repository tracks the research and implementation plan for learning indoor scanning decisions from human scan demonstrations.

The goal is to learn a high-level active scanning policy:

```text
current pose + partial map + reconstruction/SLAM quality
    -> next scan waypoint / camera orientation / stop decision
```

The first milestone is not low-level drone control. The proposed route is:

```text
human scan trajectories
    -> trajectory/action extraction
    -> IndoorScanGridEnv
    -> behavior cloning / GAIL pretraining
    -> PufferLib PPO fine-tuning
    -> waypoint interface to a drone or mobile scanning platform
```

## Documents

- [中文落地方案](docs/indoor-human-scan-learning-plan-zh.md)
- [Detailed English plan](docs/indoor-human-scan-learning-plan.md)
- [Literature sources](references/literature-sources.md)

## Immediate Next Step

Start with one real indoor scan and verify:

```text
1. The human trajectory can be replayed on a 2D/2.5D grid.
2. Ray casting produces a monotonically increasing coverage curve.
3. Human poses can be converted into high-level action labels.
```

Only after this should BC/PPO training begin.
