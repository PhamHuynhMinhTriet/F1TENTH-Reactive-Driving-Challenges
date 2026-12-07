# Challenge 2 — Run 01 Results

## Source

A terminal screenshot supplied by the user showing the four-car race summary. The visible terminal region contains the Ego, Opponent 1, and Opponent 2 sections. Opponent 3 is not visible in this screenshot.

## Transcribed values

### Ego

| Round | Lap time (s) | Top speed (m/s) | Minimum speed (m/s) |
|---:|---:|---:|---:|
| 1 | 68.099 | 6.00 | 1.10 |
| 2 | 67.950 | 6.00 | 3.55 |
| 3 | 67.599 | 6.00 | 3.57 |
| 4 | 67.410 | 6.00 | 3.63 |
| 5 | 67.831 | 6.00 | 3.71 |
| 6 | 68.099 | 6.00 | 3.64 |
| 7 | 68.831 | 6.00 | 3.45 |
| 8 | 67.958 | 6.00 | 3.62 |
| 9 | 67.380 | 6.00 | 3.80 |
| 10 | 69.730 | 6.00 | 2.00 |

- Laps shown: **10/10**
- Best lap: **67.380 s (Lap 9)**
- Average lap: **68.089 s**
- Status shown: **COMPLETED**

### Opponent 1

| Round | Lap time (s) | Top speed (m/s) | Minimum speed (m/s) |
|---:|---:|---:|---:|
| 1 | 84.119 | 5.00 | 5.00 |
| 2 | 84.132 | 5.00 | 5.00 |
| 3 | 84.120 | 5.00 | 5.00 |
| 4 | 84.120 | 5.00 | 5.00 |
| 5 | 84.120 | 5.00 | 5.00 |
| 6 | 84.109 | 5.00 | 5.00 |
| 7 | 84.130 | 5.00 | 5.00 |
| 8 | 84.120 | 5.00 | 5.00 |
| 9 | 84.120 | 5.00 | 5.00 |
| 10 | 84.120 | 5.00 | 5.00 |

- Laps shown: **10/10**
- Average lap: **84.121 s**
- Status shown: **COMPLETED**

### Opponent 2

| Round | Lap time (s) | Top speed (m/s) | Minimum speed (m/s) |
|---:|---:|---:|---:|
| 1 | 84.130 | 5.00 | 5.00 |
| 2 | 84.121 | 5.00 | 5.00 |
| 3 | 84.120 | 5.00 | 5.00 |
| 4 | 84.120 | 5.00 | 5.00 |
| 5 | 84.120 | 5.00 | 5.00 |
| 6 | 84.130 | 5.00 | 5.00 |
| 7 | 84.132 | 5.00 | 5.00 |
| 8 | 84.132 | 5.00 | 5.00 |
| 9 | 84.119 | 5.00 | 5.00 |
| 10 | 84.130 | 5.00 | 5.00 |

- Laps shown: **10/10**
- Average lap: **84.124 s**
- Status shown: **COMPLETED**

### Opponent 3

| Round | Lap time (s) | Top speed (m/s) | Minimum speed (m/s) |
|---:|---:|---:|---:|
| 1 | 84.119 | 5.00 | 5.00 |
| 2 | 84.132 | 5.00 | 5.00 |
| 3 | 84.120 | 5.00 | 5.00 |
| 4 | 84.120 | 5.00 | 5.00 |
| 5 | 84.130 | 5.00 | 5.00 |
| 6 | 84.140 | 5.00 | 5.00 |
| 7 | 84.130 | 5.00 | 5.00 |
| 8 | 84.119 | 5.00 | 5.00 |
| 9 | 84.123 | 5.00 | 5.00 |
| 10 | 84.117 | 5.00 | 5.00 |

- Laps shown: **10/10**
- Average lap: **84.125 s**
- Top speed shown: **5.00 m/s** for each displayed lap
- Status shown: **COMPLETED**

## Opponent simulator configuration

The three opponent vehicles in this run were configured through the F1TENTH Gym ROS bridge. The exact YAML configuration is archived at [../config/sim.yaml](../config/sim.yaml).

| Parameter | Configured value | Meaning |
|---|---:|---|
| Number of agents | 4 | One Ego plus three opponents. |
| Opponent start indices | [144, 294, 444] | Initial waypoint indices for Opponents 1–3. |
| Shared opponent speed | **5.0 m/s (18.0 km/h)** | Same requested speed for all three opponents. |
| Pure Pursuit lookahead | 1.5 m | Lookahead distance for opponent steering. |
| Wheelbase | 0.3302 m | Wheelbase used in steering calculation. |
| Maximum steering angle | 0.4189 rad (about 24°) | Steering clamp. |

In the bridge implementation, each opponent's steering angle is computed by Pure Pursuit and the speed command is taken from the shared opponent_speed parameter. Thus, the three opponents do not have individually tuned speed values in this configuration. The 5.00 m/s values in the lap summary are consistent with this setting.

The YAML file preserves the original machine-specific absolute paths for the Catalunya map and waypoint CSV. Those two paths must be updated when using the configuration on another computer.

## Track length and average-speed calculation

### Catalunya track length

The one-lap distance was calculated from the repository's Catalunya centerline waypoint file:

- Source: F1Tenth-Repository/src/waypoints/catalunya_centerline.csv
- Number of centerline points: 7,684
- Sum of distances between consecutive (x, y) points: 499.114 m
- Closing segment from the final point back to the first point: 0.085 m
- **Calculated closed-loop centerline length: 499.200 m per lap**

### Ego average speed

The average speed is calculated using the centerline lap distance and the arithmetic mean of the 10 recorded Ego lap times:

Average speed = (10 × lap distance) / (10-lap total time)

Equivalently, because the reported mean lap time is the arithmetic mean:

Average speed = 499.200 m / mean Ego lap time

| Metric | Value |
|---|---:|
| Mean Ego lap time (10 laps) | 68.089 s |
| Distance per lap | 499.200 m |
| Total Ego distance (10 laps) | 4,992.000 m |
| **Calculated Ego average speed** | **7.33 m/s (26.39 km/h)** |

This is a calculated average based on the centerline distance, not a directly measured odometry-average speed. It assumes each completed Ego lap corresponds to one traversal of the centerline length.
