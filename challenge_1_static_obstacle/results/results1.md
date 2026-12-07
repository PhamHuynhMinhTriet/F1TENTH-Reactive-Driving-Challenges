# Challenge 1 — Static Obstacles: Run Results

## Run summary

| Metric | Recorded result |
|---|---:|
| Track | Catalunya |
| Run target | 10 laps |
| Laps recorded in terminal summary | 10 |
| Collision count | 0 (confirmed by the user) |
| Best lap | 40.749 s (Round 5) |
| Mean lap time | 41.170 s |
| Top speed (all rounds) | 11.82 m/s |
| Static obstacle count | 5 required by the task; exact setup for this run not independently documented |

## Track length and average-speed calculation

### Catalunya track length

The one-lap distance was calculated from the repository's Catalunya centerline waypoint file:

- Source: `F1Tenth-Repository/src/waypoints/catalunya_centerline.csv`
- Number of centerline points: 7,684
- Sum of distances between consecutive `(x, y)` points: 499.114 m
- Closing segment from the final point back to the first point: 0.085 m
- **Calculated closed-loop centerline length: 499.200 m per lap**

For consecutive points, the Euclidean segment length is:

`d_i = sqrt((x_i - x_(i-1))^2 + (y_i - y_(i-1))^2)`

The total closed-loop length is the sum of all consecutive segment lengths plus the final-to-first closing segment. The CSV coordinates are already expressed in meters, so the map YAML pixel resolution is not applied again.

### Ego average speed

The average speed is calculated using the centerline lap distance and the arithmetic mean of the 10 recorded lap times:

`Average speed = (10 × lap distance) / (10-lap total time)`

Equivalently, because the reported mean lap time is the arithmetic mean:

`Average speed = 499.200 m / mean lap time`

| Metric | Value |
|---|---:|
| Mean lap time (10 laps) | 41.170 s |
| Distance per lap | 499.200 m |
| Total distance (10 laps) | 4,992.000 m |
| **Calculated Ego average speed** | **12.13 m/s (43.65 km/h)** |

This is a calculated average based on the centerline distance, not a directly measured odometry-average speed. It assumes each completed lap corresponds to one traversal of the centerline length.

## Per-lap data

| Round | Lap time (s) | Top speed (m/s) | Min speed (m/s) |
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

## Evidence links

- [Simulation video](https://youtu.be/ssw7u7taKQ0)
- [ROS bag folder on Google Drive](https://drive.google.com/drive/folders/1_Rny1aLaqo3LQSjUIn4rqKoLQ-liZbA4) 

## Controller parameters reported for this run

| Parameter | Value |
|---|---:|
| vmax | 12.0 |
| max_range | 30.0 |
| decel | 6.0 |
| dmargin | 1.5 |
| half_width | 0.3 |
| autotune | false |
| Target laps | 10 |

## Notes

- Lap times and speed values above are transcribed from the terminal output supplied by the user.
- The user confirmed that this run had zero collisions.
- The terminal output reports a 10-lap summary. The complete video and ROS bag should be retained as supporting evidence.
- The 5-static-obstacle requirement is part of the Challenge 1 task. The exact obstacle setup in this particular run should be confirmed against the simulator recording before claiming that the official configuration was met.
- The command shown in the supplied terminal output uses `fast_gap_catalunya_10laps.py` and parameters such as `vmax`, `max_range`, and `max_laps`. The repository's uploaded `disparity_controller.py` uses a different parameter interface (`max_speed`, `max_lidar_range`, `target_laps`, etc.). Confirm which exact source file produced this run, and upload that matching source if it is the evaluated controller.
- The PNG map preview is not present in the GitHub Maps folder at the time of this review.
