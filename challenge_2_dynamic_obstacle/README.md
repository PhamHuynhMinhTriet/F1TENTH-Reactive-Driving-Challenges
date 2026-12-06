# Challenge 2 — Dynamic Obstacle

## Objective

Test the ego vehicle on the **Catalunya track** against **3 additional vehicles** acting as dynamic obstacles. The initial arrangement is described in the course notes as consecutive vehicles with **5 m spacing**, with the ego vehicle starting behind them. The ego vehicle must overtake the other vehicles and complete the required **10 consecutive laps without collision**, subject to the instructor's official rules.

> Confirm whether the 10-lap and collision-free requirement applies to every vehicle or specifically to the ego vehicle using the latest instructor handout. This README deliberately does not assume an interpretation beyond the available course notes.

## Implementation

| Item | Status |
|---|---|
| Assigned track | Catalunya |
| Dynamic-obstacle controller source | Pending |
| Opponent vehicle topics / namespaces | Pending verification |
| Initial vehicle positions | Pending verification |
| Overtaking logic and state machine | Pending |
| Verified launch command | Pending |
| Controller parameters | Pending |

## Controller behavior to document

- Opponent detection and relative-position calculation
- Approach behavior and safe following distance
- Passing-side selection
- Overtaking maneuver and clearance checks
- Return-to-racing-line behavior
- Collision avoidance and fail-safe behavior
- Lap counting and stopping conditions

## Test procedure

1. Launch Catalunya and all required vehicles.
2. Set up the initial vehicle positions and spacing according to the official task.
3. Start the ego controller and verify all required topics.
4. Observe and record each overtake, lap completion, and any collision.
5. Save video and rosbag evidence for the attempt.
6. Record the exact controller revision and simulator configuration.

## Results

| Run | Git commit | Laps completed | Overtakes completed | Collision-free? | Best lap time | Evidence |
|---|---|---:|---:|---|---:|---|
| Pending | — | — | — | — | — | — |

No successful result is claimed until the run has been completed and checked.

## Evidence

- Videos: Pending
- Rosbags: Pending
- Screenshots: Pending
- Results / lap-time log: Pending
