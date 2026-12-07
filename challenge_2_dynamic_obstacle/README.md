# Challenge 2 — Dynamic Obstacles

## 1. Objective

Evaluate the ego vehicle on the Catalunya track with three additional vehicles acting as dynamic obstacles. The project task description currently available indicates a convoy-style initial arrangement with approximately 5 m spacing and the ego vehicle starting behind the opponents. Confirm the exact setup, passing requirements, and lap requirements against the instructor's official handout.

## 2. Challenge setup and repository assets

| Asset | Location / link | Notes |
|---|---|---|
| Catalunya track map preview | [Catalunya map](maps/Catalunya_map.webp) | Track reference image supplied for this challenge. |
| Race summary screenshot — upper section | [Four-car race summary (Ego, Opponent 1, Opponent 2)](screenshots/challenge2_four_car_race_summary.png) | Shows Ego, Opponent 1, and Opponent 2. |
| Race summary screenshot — lower section | [Opponent 3 summary](screenshots/challenge2_opponent3_summary.jpg) | Shows Opponent 3 completing 10/10 laps. |
| Reference / demonstration video | [YouTube video](https://youtu.be/YPHi864jd_c) | User-provided reference link. Do not treat this as a recording of the user's own evaluated run unless verified. |
| ROS bag / supporting files | [Google Drive folder](https://drive.google.com/drive/folders/16x1dm8bYM-IT3xf_W5HoMsvuB2cmCxTc?hl=vi) | User-provided folder. Reviewer access and its contents still need to be checked. |

## 3. Telemetry topics

The four-car lap monitor subscribes to the following odometry topics:

| Vehicle | ROS 2 topic |
|---|---|
| Ego | `/ego_racecar/odom` |
| Opponent 1 | `/opp_racecar/odom` |
| Opponent 2 | `/opp2_racecar/odom` |
| Opponent 3 | `/opp3_racecar/odom` |

The lap monitor records each vehicle's lap count and lap times independently. The Ego vehicle's reactive controller publishes the driving command; the opponent odometry subscriptions are used for monitoring and do not by themselves prove that the opponents are controlled by this node.

## 4. Run 01 — recorded results

The two supplied terminal screenshots together show all four vehicles completing 10/10 laps:

- Ego: best lap 67.380 s (Lap 9); average lap 68.089 s.
- Opponent 1: average lap 84.121 s.
- Opponent 2: average lap 84.124 s.
- Opponent 3: average lap 84.125 s.

See [Run 01 results](results/run_01_results.md) for the full per-lap tables and evidence limitations.

## 5. Evidence

- A video of the user's own complete evaluated run, if the linked YouTube video is only a reference.
- A ROS bag from the same run, with relevant scan, drive, and all four odometry topics.
- Evidence of the initial vehicle spacing and the required overtaking behavior.
- Collision status and the official task's lap / completion criteria.
- Controller source and exact launch command / parameters used for the evaluated run.

Large ROS bag files should remain in cloud storage or Git LFS rather than being committed as ordinary Git blobs. Verify that the instructor can access the shared Drive folder without requesting private permissions.

## 6. Evidence status

**Four-car lap summary documented — not yet marked PASS.** The two screenshots together show all four vehicles completing 10/10 laps. They do not establish collision status, initial spacing, or overtaking events.
## 7. Controller source and overview

The submitted four-car monitoring and Ego reactive-driving controller is stored at [`controller/dangoknhat.py`](controller/dangoknhat.py). It implements a Disparity Extender reactive controller for the Ego vehicle and independent lap timers for Ego plus three opponent odometry streams.

### ROS 2 interfaces

- Subscribes to `/scan` for Ego reactive driving.
- Subscribes to `/ego_racecar/odom`, `/opp_racecar/odom`, `/opp2_racecar/odom`, and `/opp3_racecar/odom` for per-car lap timing and speed statistics.
- Publishes Ackermann drive commands to `/drive` for Ego only.

### Run instructions

From a ROS 2 Humble environment with the required packages installed and the simulator topics active:

```bash
source /opt/ros/humble/setup.bash
python3 controller/dangoknhat.py
```

The script's default target is 10 laps per car. Its default Ego maximum speed is 6.0 m/s. Check the simulator topic names and parameters before running. The opponent odometry subscriptions monitor the opponent cars; this script does not publish control commands for those opponents.

The uploaded source passed a Python syntax compilation check. This confirms syntax only, not a full simulator run or collision-free performance.
