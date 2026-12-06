# F1TENTH Reactive Driving Challenges

A ROS 2-based F1TENTH project repository for two reactive-driving competition tasks:

1. **Challenge 1 — Static Obstacle**
2. **Challenge 2 — Dynamic Obstacle**

The repository is organized so that each challenge has its own controller, configuration, test results, and evidence. Shared explanations and setup instructions belong in `common/`.

> **Project status:** Documentation structure initialized. Controller source code, verified parameters, test results, and evidence are to be added after validation. No lap times or successful runs are claimed in this README.

## Repository structure

```text
.
├── README.md
├── .gitignore
├── common/
│   └── README.md
├── challenge_1_static_obstacle/
│   └── README.md
├── challenge_2_dynamic_obstacle/
│   └── README.md
└── docs/
    └── README.md
```

## Challenges

| Challenge | Scenario | Main objective |
|---|---|---|
| [Challenge 1 — Static Obstacle](challenge_1_static_obstacle/README.md) | Track containing 5 static obstacles | Complete 10 consecutive laps without collision |
| [Challenge 2 — Dynamic Obstacle](challenge_2_dynamic_obstacle/README.md) | Ego vehicle interacts with 3 additional vehicles, initially arranged with 5 m spacing | Overtake the other vehicles and complete the required 10-lap run without collision |

The exact competition wording and evaluation conditions should be checked against the instructor's latest handout before final submission.

## Environment

- ROS 2: Humble (current project environment)
- Simulator: F1TENTH / AutoDRIVE (confirm the exact simulator version used for each recorded run)
- Language: Python
- Operating system: Ubuntu (version to be documented)

## Track assignment

**Assigned track: TO BE VERIFIED.**

The existing controller work has used files named for Catalunya, while previous course information may indicate a different assigned track. Do not treat the track as confirmed until it is checked against the instructor's assignment.

## Quick navigation

- [Shared setup and algorithm notes](common/README.md)
- [Static obstacle challenge](challenge_1_static_obstacle/README.md)
- [Dynamic obstacle challenge](challenge_2_dynamic_obstacle/README.md)
- [Reports and presentation material](docs/README.md)

## Evidence and reproducibility

For each official run, record:
- controller filename and Git commit
- simulator map / track and obstacle configuration
- launch and execution commands
- lap count and collision status
- lap times, where required
- rosbag, video, and screenshots
- any known limitations or failed attempts

Large ROS bag files and videos may exceed GitHub's normal file-size limits. Keep them outside the repository or use Git LFS / an approved hosting location, then add a stable link and a short description here.

## Academic integrity

Only publish results that were actually observed and verified. Mark unfinished items as **Pending** rather than filling them with estimated values.
