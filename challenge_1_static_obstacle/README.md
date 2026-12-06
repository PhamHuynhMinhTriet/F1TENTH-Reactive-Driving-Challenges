# Challenge 1 — Static Obstacle

## Objective

Configure the **Catalunya track** with **5 static obstacles** and complete **10 consecutive laps without collision**, subject to the instructor's official competition rules.

## Implementation and assets

| Item | Status |
|---|---|
| Assigned track | Catalunya |
| Static-obstacle map | Available locally; repository upload pending |
| Test video | Available locally; repository upload pending |
| ROS bag | Available locally; repository upload pending |
| Known ROS bag directory | `~/race/bags/f1tenth_static_01/` |
| Reactive controller source | To be added |
| Verified launch command | To be documented |
| Controller parameters | To be documented |

The local ROS bag is identified as `f1tenth_static_01`. Large bag database files should not be committed directly unless their size is suitable for GitHub; use Git LFS or an approved external storage link when necessary.

## Test procedure

1. Start the simulator on Catalunya with the five static obstacles.
2. Start the ego vehicle and the Challenge 1 controller.
3. Verify that the LiDAR scan and drive command topics are active.
4. Run the complete attempt and monitor lap count and collision status.
5. Preserve the video and rosbag from the corresponding test.
6. Record the exact controller revision and configuration used.

## Results

| Run | Git commit | Laps completed | Collision-free? | Best lap time | Evidence |
|---|---|---:|---|---:|---|
| Pending verification | — | — | — | — | Local video / rosbag available |

**Important:** Having the map, video, and rosbag available does not by itself establish a 10/10 collision-free result. Enter the final lap count and times only after checking the recording and run log.

## Evidence

- Static-obstacle map: Available locally; upload pending
- Test video: Available locally; upload pending
- ROS bag: `~/race/bags/f1tenth_static_01/`; upload / external link pending
- Screenshots: Pending
- Results / lap-time log: Pending
