# F1TENTH Reactive Driving Challenges

A ROS 2-based F1TENTH reactive-driving project for two competition tasks on the **Catalunya track**:

- **Challenge 1 — Static Obstacles**
- **Challenge 2 — Dynamic Obstacles**

This is the single main README for the repository. Challenge-specific assets and evidence are stored in their respective folders.

> **Current evidence status:** Challenge 1 controller source, video link, Catalunya GIMP project file, and a user-reported 10-lap / zero-collision result summary are recorded. The user has re-uploaded the ROS bag, but its public share link has not yet been added to this repository. The PNG map preview is pending. Challenge 2 results are not yet available.

## 1. Project overview

| Item | Configuration |
|---|---|
| Assigned track | **Catalunya** |
| ROS 2 | Humble |
| Simulator | F1TENTH / AutoDRIVE |
| Main language | Python |
| Controller approach | Disparity Extender, gap selection, speed planning, and lap timer (see submitted source) |

Record the exact simulator version, Ubuntu version, controller revision, and competition configuration for each evaluated run.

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
│   ├── results/
│   └── controller/
│       └── disparity_controller.py
├── challenge_2_dynamic_obstacle/
│   ├── maps/
│   ├── videos/
│   ├── rosbags/
│   └── results/
└── docs/
```

## 3. Shared system and controller

Challenge 1's submitted controller is stored in `challenge_1_static_obstacle/controller/`. Keep genuinely reusable code in `common/`. The following information should be documented alongside the controller source:

- ROS 2 workspace setup and build instructions
- Simulator version and launch procedure
- Reactive-controller architecture and algorithm
- LiDAR input and drive-command topics
- Controller parameters and their meanings
- Lap-counting and collision-detection method

Verify topic names in the active simulator before running:

```bash
ros2 topic list
ros2 topic info /scan
ros2 topic info /drive
```

The topic names above are examples to inspect; confirm the actual topics in the running simulator.

## 4. Challenge 1 — Static Obstacles

### Objective

Run on the **Catalunya track with 5 static obstacles** and complete **10 consecutive laps without collision**, subject to the instructor's official competition rules.

### Submitted assets

| Item | Current status | Location |
|---|---|---|
| Catalunya map source | Uploaded as a GIMP project (`.xcf`) | [Map file](challenge_1_static_obstacle/maps/Catalunya_map.xcf) |
| Map preview | PNG not present in the GitHub Maps folder at the time of this review | [Maps folder](challenge_1_static_obstacle/maps/) |
| Simulation video | YouTube link provided | [Watch Challenge 1 video](https://youtu.be/ssw7u7taKQ0) |
| ROS bag | Google Drive folder link added; reviewer access should be tested in an incognito window | [Open ROS bags on Google Drive](https://drive.google.com/drive/folders/1_Rny1aLaqo3LQSjUIn4rqKoLQ-liZbA4) |
| Controller source | Uploaded: Disparity Extender + lap timer | [disparity_controller.py](challenge_1_static_obstacle/controller/disparity_controller.py) |
| Run metrics | Terminal summary transcribed; zero collisions confirmed by the user | [Challenge 1 run results](challenge_1_static_obstacle/results/run_01_results.md) |

**Evidence note:** The terminal output supplied by the user reports 10 completed laps. The user confirmed zero collisions for this run. The video and ROS bag should be retained to let the instructor independently review the attempt.

### Test procedure

1. Start the Catalunya simulator with the five static obstacles.
2. Start the ego vehicle and the Challenge 1 controller.
3. Verify the required LiDAR and drive-command topics.
4. Run the attempt while monitoring lap count and collision status.
5. Save the video and rosbag from the same attempt.
6. Record the controller Git commit, launch command, and parameter values.

### Results — Challenge 1

| Metric | Recorded result |
|---|---|
| Track | Catalunya |
| Static obstacles | 5 required by the task; exact setup in this run still needs evidence confirmation |
| Required laps | 10 |
| Laps in terminal summary | **10** |
| Collisions during the attempt | **0 (confirmed by the user)** |
| Best lap | **40.749 s (Round 5)** |
| Mean lap time | **41.170 s** |
| Top speed | **11.82 m/s** |
| Detailed lap data | [Challenge 1 run results](challenge_1_static_obstacle/results/run_01_results.md) |
| Video evidence | [YouTube — Challenge 1 simulation](https://youtu.be/ssw7u7taKQ0) |
| ROS bag evidence | [Google Drive ROS bags folder](https://drive.google.com/drive/folders/1_Rny1aLaqo3LQSjUIn4rqKoLQ-liZbA4) — access permission not independently verified |

The terminal summary and user confirmation support the recorded 10-lap, zero-collision result. Before labeling the official task **PASS**, make sure the video / ROS bag demonstrates the required 5-static-obstacle configuration and the complete attempt.

## 5. Challenge 2 — Dynamic Obstacles

### Objective

Test the ego vehicle on the **Catalunya track** with **3 additional vehicles** acting as dynamic obstacles. The task description available for this project indicates a consecutive vehicle arrangement with **5 m spacing**, with the ego vehicle starting behind the other vehicles and required to overtake them.

Confirm all exact lap, collision, and overtaking conditions against the instructor's official handout before treating a run as an official result.

### Submitted assets and implementation status

| Item | Current status |
|---|---|
| Track | Catalunya |
| Dynamic obstacle vehicles | 3 required; test evidence not present in the repository |
| Initial spacing | 5 m according to the available task description; confirm with official handout |
| Overtaking controller source | Not present in the current repository tree |
| Map / simulator configuration | Not uploaded |
| Test video | Not uploaded |
| ROS bag | Not uploaded |
| Run metrics | Not available |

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
2. Set up the initial positions and spacing according to the official task.
3. Start the ego controller and verify the required topics.
4. Record overtakes, lap completion, and collision events.
5. Save video and rosbag evidence for the attempt.
6. Record the exact controller revision and simulator configuration.

### Results — Challenge 2

| Metric | Verified result |
|---|---|
| Track | Catalunya |
| Dynamic obstacle vehicles | 3 required |
| Initial spacing | 5 m (subject to official handout confirmation) |
| Overtakes completed | **Pending test evidence** |
| Laps completed | **Pending test evidence** |
| Collisions during the attempt | **Pending test evidence** |
| Best lap time | **Not provided / not verified** |
| Overall result | **Not yet tested / not verified** |

No successful Challenge 2 result is claimed until the run has been recorded and checked against the official rules.

## 6. Evidence and reproducibility

For every official attempt, preserve:

- Video showing the complete run
- ROS bag from the same attempt, with topic information
- Map and obstacle configuration
- Controller source revision / Git commit
- Exact launch command and parameter values
- Lap count, collision status, overtaking count (for Challenge 2), and measured lap times
- Logs or screenshots supporting the reported metrics

For ROS bags and videos that are too large for normal GitHub uploads, use Git LFS or a shareable cloud-storage link. Check that the instructor can open the link without signing in to a private account.

## 7. Result reporting rules

- Use **PASS** only when every required condition is supported by the submitted evidence.
- Report actual lap counts and collision events; do not infer success from a video title or a file being present.
- Keep Challenge 1 and Challenge 2 results separate.
- Record the run date, controller commit, and parameters for reproducibility.
- Use **Pending verification** when evidence is missing, private, incomplete, or has not yet been reviewed.

## 8. References

The instructor's latest project handout and official competition rules take precedence over this README.
