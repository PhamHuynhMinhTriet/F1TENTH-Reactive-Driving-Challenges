# F1TENTH Reactive Driving Challenges

A ROS 2-based F1TENTH reactive-driving project for two competition tasks on the **Catalunya track**.

- **Challenge 1 — Static Obstacle**
- **Challenge 2 — Dynamic Obstacle**

This is the **single main README** for the entire repository. Challenge folders contain the corresponding maps, source code, videos, rosbags, and result evidence.

> **Project status:** The Challenge 1 static-obstacle map has been added according to the project progress. Videos, rosbags, controller source, verified launch commands, parameters, and validated results still need to be added or checked. No unverified performance result is claimed.

## 1. Project overview

The goal is to develop and evaluate a reactive controller for an F1TENTH vehicle in the simulator, then test it in two obstacle scenarios.

| Item | Configuration |
|---|---|
| Assigned track | **Catalunya** |
| ROS 2 | Humble |
| Simulator | F1TENTH / AutoDRIVE |
| Main language | Python |
| Controller approach | Reactive driving; final implementation details to be documented |

Record the exact simulator version, Ubuntu version, and competition configuration used for each official run.

## 2. Repository structure

```text
F1TENTH-Reactive-Driving-Challenges/
├── README.md
├── .gitignore
├── common/
│   └── controller/
├── challenge_1_static_obstacle/
│   ├── maps/
│   ├── videos/
│   ├── rosbags/
│   └── results/
├── challenge_2_dynamic_obstacle/
│   ├── maps/
│   ├── videos/
│   ├── rosbags/
│   └── results/
└── docs/
```

## 3. Shared system and controller

Shared code and configuration belong in `common/`. The final documentation should include:

- ROS 2 workspace setup and build instructions
- Simulator version and launch procedure
- Reactive-controller architecture and algorithm
- LiDAR input and drive-command topics
- Controller parameters and their meanings
- Lap-counting and collision-detection method

Verify topic names in the active simulator before running. Useful inspection commands include:

```bash
ros2 topic list
ros2 topic info /scan
ros2 topic info /drive
```

The topic names above are examples to check, not a guarantee that every launch uses those exact names.

## 4. Challenge 1 — Static Obstacle

### Objective

Configure the **Catalunya track with 5 static obstacles** and complete **10 consecutive laps without collision**, subject to the instructor's official competition rules.

### Implementation and assets

| Item | Status |
|---|---|
| Assigned track | Catalunya |
| Static-obstacle map | **Uploaded** — see [maps folder](challenge_1_static_obstacle/maps/) |
| Test video | Upload pending — see [videos folder](challenge_1_static_obstacle/videos/) |
| ROS bag | Available locally; upload or external link pending |
| Known local ROS bag directory | `~/race/bags/f1tenth_static_01/` |
| Reactive-controller source | To be added |
| Verified launch command | To be documented |
| Controller parameters | To be documented |

The local ROS bag is identified as `f1tenth_static_01`. Check its size before committing it to GitHub. For a large recording, use Git LFS or an approved external storage link.

### Test procedure

1. Start the Catalunya simulator with the five static obstacles.
2. Start the ego vehicle and the Challenge 1 controller.
3. Verify that the required LiDAR and drive-command topics are active.
4. Run the complete attempt and monitor lap count and collision status.
5. Preserve the video and rosbag corresponding to that exact attempt.
6. Record the controller Git commit and configuration used.

### Results

| Run | Git commit | Laps completed | Collision-free? | Best lap time | Evidence |
|---|---|---:|---|---:|---|
| Pending verification | — | — | — | — | Video / rosbag pending upload |

Having a map, video, or rosbag does not by itself prove a 10/10 collision-free result. Enter final lap counts and times only after checking the recording and run log.

## 5. Challenge 2 — Dynamic Obstacle

### Objective

Test the ego vehicle on the **Catalunya track** with **3 additional vehicles** acting as dynamic obstacles. The available task description indicates that the vehicles are arranged consecutively with **5 m spacing**, with the ego vehicle starting behind them, and that the ego vehicle must overtake them.

The exact 10-lap, collision, and vehicle-completion conditions must be checked against the instructor's official competition rules before recording the final result.

### Implementation and assets

| Item | Status |
|---|---|
| Assigned track | Catalunya |
| Three dynamic-obstacle vehicles | Required; setup to be verified |
| Initial spacing | 5 m, subject to official task confirmation |
| Opponent topics / namespaces | To be verified |
| Overtaking logic | To be documented |
| Dynamic-obstacle controller source | To be added |
| Map / simulator configuration | To be documented |
| Test video | Pending |
| ROS bag | Pending |
| Verified launch command | To be documented |
| Controller parameters | To be documented |

### Controller behavior to document

- Opponent detection and relative-position calculation
- Approach and safe-following behavior
- Passing-side selection
- Overtaking maneuver and clearance checks
- Return-to-racing-line behavior
- Collision avoidance and fail-safe behavior
- Lap counting and stopping conditions

### Test procedure

1. Launch Catalunya and all required vehicles.
2. Set up the initial vehicle positions and spacing according to the official task.
3. Start the ego controller and verify the required topics.
4. Observe and record overtakes, lap completion, and collisions.
5. Save video and rosbag evidence for the attempt.
6. Record the exact controller revision and simulator configuration.

### Results

| Run | Git commit | Laps completed | Overtakes completed | Collision-free? | Best lap time | Evidence |
|---|---|---:|---:|---|---:|---|
| Pending verification | — | — | — | — | — | Pending |

No successful result is claimed until the run has been completed and checked against the official rules.

## 6. Evidence and reproducibility

For every recorded attempt, preserve:

- Video of the complete run
- ROS bag and its topic information
- Map and obstacle configuration
- Controller source revision / Git commit
- Exact launch command and parameter values
- Lap count, collision status, and measured lap times
- Screenshots or logs that support the reported result

Large videos and ROS bag files may exceed GitHub's normal file-size limits. If hosted externally, add a stable shareable link in the relevant challenge section or folder and ensure the instructor has permission to view it.

## 7. Results policy

Only report values that are supported by the actual run, video, rosbag, or logs. Use **Pending** for anything not yet measured or verified. Do not treat a successful build or the presence of evidence files as proof that a competition objective has been achieved.

## 8. References

The instructor's latest project handout and competition rules take precedence over any summary in this README.
