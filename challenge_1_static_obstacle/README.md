# Challenge 1 — Static Obstacles

## 1. Objective

Complete **10 consecutive laps** on the **Catalunya track** while navigating **5 static obstacles**, without collision, following the instructor's official task rules.

This folder keeps the Challenge 1 controller, map assets, run results, videos, and ROS bag references separate from Challenge 2.

## 2. Challenge setup

| Item | Requirement / recorded information |
|---|---|
| Track | Catalunya |
| Obstacle type | Static |
| Required obstacle count | 5 |
| Target laps | 10 consecutive laps |
| Collision requirement | 0 collisions |
| Simulator | F1TENTH / AutoDRIVE |
| ROS 2 distribution | Humble |

The five-obstacle count and zero-collision requirement are the task requirements and reported run condition. The exact five-obstacle placement for the recorded run should be checked against the simulator video or map before final submission.

## 3. Repository contents

| Path | Description |
|---|---|
| `controller/disparity_controller.py` | Uploaded reactive controller source |
| `maps/Catalunya_map.xcf` | Catalunya map project file |
| `maps/` | Map assets and previews |
| `results/results1.md` | Per-lap statistics, parameters, and evidence notes |
| `videos/` | Challenge 1 simulation video reference |
| `rosbags/` | ROS 2 bag evidence location |

## 4. Controller overview

The uploaded source is `controller/disparity_controller.py`. It is a LiDAR-based reactive driving controller. Review the source file for the exact implementation and parameter names before running it.

The run-results record also contains a reported command/parameter set for `fast_gap_catalunya_10laps.py` (`vmax`, `max_range`, `decel`, and related values). That script name and parameter interface differ from the uploaded `disparity_controller.py` interface. **The exact controller source used to produce Run 01 must be confirmed**; do not assume these are the same file.

## 5. Run 01 — recorded results

The user-provided terminal summary was transcribed into [results1.md](results/results1.md).

| Metric | Recorded result |
|---|---:|
| Laps completed | **10/10** |
| Collision count | **0** |
| Best lap | **40.749 s — Round 5** |
| Average lap | **41.170 s** |
| Top speed | **11.82 m/s** |
| Track | Catalunya |

### Lap times

| Round | Lap time (s) | Top speed (m/s) | Minimum speed (m/s) |
|---:|---:|---:|---:|
| 1 | 41.520 | 11.82 | 1.05 |
| 2 | 41.110 | 11.82 | 5.48 |
| 3 | 41.179 | 11.82 | 5.36 |
| 4 | 40.811 | 11.82 | 5.50 |
| 5 | **40.749** | 11.82 | 5.38 |
| 6 | 41.300 | 11.82 | 5.41 |
| 7 | 40.991 | 11.82 | 5.39 |
| 8 | 41.280 | 11.82 | 5.48 |
| 9 | 41.060 | 11.82 | 5.50 |
| 10 | 41.700 | 11.82 | 2.00 |

### Calculated track length and Ego average speed

The Catalunya centerline file contains 7,684 points. Summing the Euclidean distances between consecutive points (499.114 m) and adding the closing segment (0.085 m) gives a **closed-loop centerline length of 499.200 m per lap**.

Using the 10-lap mean time of 41.170 s:

- Total distance for 10 laps: 4,992.000 m
- **Calculated Ego average speed: 12.13 m/s (43.65 km/h)**

The calculation uses `average speed = 499.200 m / mean lap time`. The CSV coordinates are already in meters; the map pixel resolution is not applied again. This is a calculated centerline-based average, not a direct odometry measurement. See [detailed calculation and results](results/results1.md).

## 6. Evidence

- **Simulation video:** [Watch Challenge 1 run](https://youtu.be/ssw7u7taKQ0)
- **ROS bag:** [Open the Google Drive folder](https://drive.google.com/drive/folders/1_Rny1aLaqo3LQSjUIn4rqKoLQ-liZbA4)
- **Map source:** [Catalunya_map.xcf](maps/Catalunya_map.xcf)
- **Detailed results:** [Run 01 results](results/results1.md)

The Drive folder's contents and reviewer permissions have not been independently verified. The video and bag should correspond to the same evaluated attempt.

## 7. Reported controller parameters

| Parameter | Reported value |
|---|---:|
| vmax | 12.0 |
| max_range | 30.0 |
| decel | 6.0 |
| dmargin | 1.5 |
| half_width | 0.3 |
| autotune | false |
| Target laps | 10 |

These values are transcribed from the run record. Verify them against the exact controller source and launch command used for the recorded attempt.

## 8. Reproduction checklist

1. Use the Catalunya track and configure the five static obstacles according to the official task.
2. Start the F1TENTH / AutoDRIVE simulator and verify the ROS 2 topics.
3. Run the exact controller source and parameters used for the evaluated attempt.
4. Record the complete run video and ROS bag from the same attempt.
5. Confirm 10 consecutive laps and zero collisions.
6. Preserve the controller revision, launch command, map, and evidence links.

Useful topic checks (confirm the actual names in the running simulator):

```bash
ros2 topic list
ros2 topic info /scan
ros2 topic info /drive
```

