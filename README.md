# F1TENTH Reactive Driving Challenges

A ROS 2-based F1TENTH reactive-driving project for two competition tasks on the **Catalunya track**:

- **Challenge 1 — Static Obstacles**
- **Challenge 2 — Dynamic Obstacles**

This is the single main README for the repository. Challenge-specific assets and evidence are stored in their respective folders.

> **Current evidence status:** Challenge 1 evidence is documented in its folder. Challenge 2 now has a dedicated README and a transcribed partial terminal result summary. The two supplied Challenge 2 screenshots together confirm 10/10 laps for Ego and all three opponents. The user-provided Drive folder and YouTube reference are linked from the Challenge 2 README. Map preview and screenshot binary assets are being added to their referenced paths.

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

Test the ego vehicle on the **Catalunya track** with **3 additional vehicles** acting as dynamic obstacles. The task description available for this project indicates a consecutive vehicle arrangement with **5 m spacing**, with the ego vehicle starting behind the other vehicles and required to overtake them. Confirm exact requirements against the instructor's official handout.

### Submitted assets

| Item | Status / location |
|---|---|
| Challenge 2 documentation | [Challenge 2 README](challenge_2_dynamic_obstacle/README.md) |
| Catalunya map preview | [Challenge 2 maps folder](challenge_2_dynamic_obstacle/maps/) — preview file still needs to be committed |
| Terminal race summary | [Challenge 2 screenshots folder](challenge_2_dynamic_obstacle/screenshots/) — screenshot file still needs to be committed |
| Transcribed results | [Run 01 results](challenge_2_dynamic_obstacle/results/run_01_results.md) |
| Supporting files / ROS bags | [User-provided Google Drive folder](https://drive.google.com/drive/folders/16x1dm8bYM-IT3xf_W5HoMsvuB2cmCxTc?hl=vi) — contents and reviewer access not independently verified |
| Reference video | [User-provided YouTube video](https://youtu.be/YPHi864jd_c) — not assumed to be the user's own evaluated run |

### Results — Challenge 2

The supplied terminal screenshot visibly reports:

| Vehicle | Laps shown | Average lap |
|---|---:|---:|
| Ego | **10/10** | **68.089 s** |
| Opponent 1 | **10/10** | **84.121 s** |
| Opponent 2 | **10/10** | **84.124 s** |
| Opponent 3 | **10/10** | **84.125 s** |

Ego's best lap in the screenshot is **67.380 s (Lap 9)**. The two screenshots document all four cars completing 10 laps, but do not show collision status, initial 5 m spacing, or overtaking count. Therefore, the official result remains **pending full task verification**.

See the [detailed Challenge 2 results](challenge_2_dynamic_obstacle/results/run_01_results.md) and [Challenge 2 README](challenge_2_dynamic_obstacle/README.md). The submitted [four-car controller source](challenge_2_dynamic_obstacle/controller/dangoknhat.py) is also included.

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
