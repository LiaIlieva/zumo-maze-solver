# Zumo Maze Solver

An Arduino sketch that lets a **Pololu Zumo** robot drive through a maze on its own, using three analog IR distance sensors.

<!-- Add a GIF or video of the robot running here, e.g.:
![Demo](media/demo.gif) -->

## How it works

The robot drives forward and keeps checking three sensors: **front**, **left** and **right**. On every loop it:

1. **Reads the sensors** and smooths the side readings with an exponential moving average, which filters out sensor noise.
2. **Stays centered** between the walls with a proportional (P) controller. A small deadband stops it from wobbling when it is already roughly centered.
3. **Decides where to go** using a simple decision table, with a preference for turning right:

| Front wall | Left wall | Right wall | Action |
|:----------:|:---------:|:----------:|--------|
| no  | yes | yes | Go straight |
| no  | yes | no  | Turn right |
| no  | no  | yes | Turn left |
| no  | no  | no  | Go straight |
| yes | any | no  | Turn right |
| yes | no  | yes | Turn left |
| yes | yes | yes | Turn 180° (dead end) |

4. **Waits after each turn.** A short cooldown stops the robot from turning again straight away while the sensors still see the old corner.

> Turns are open-loop: the robot spins in place for a fixed time that was calibrated by testing.

## Hardware

- Pololu Zumo robot (Zumo Shield + Arduino Uno or compatible)
- 3 × analog IR distance sensors (e.g. Sharp GP2Y0A-series)

| Sensor | Pin |
|--------|-----|
| Front  | A3  |
| Left   | A0  |
| Right  | A1  |

## Getting started

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Install the **ZumoShield** library: *Tools → Manage Libraries →* search "ZumoShield".
3. Open `zumo_maze_solver/zumo_maze_solver.ino`, pick your board and port, and upload.
4. Open the Serial Monitor (9600 baud) to watch live sensor readings and motor speeds while tuning.

## Tuning

Every parameter is at the top of the sketch. These are the ones you'll most likely need to change:

| Parameter | What it does |
|-----------|--------------|
| `BASE_SPEED` | Forward cruising speed (0–400) |
| `WALL_THRESHOLD` | Front reading that counts as a wall ahead |
| `SIDE_TURN_THRESH` | Side reading below which an opening is detected |
| `TURN_90_MS` | Spin time for a 90° turn. Depends on the floor surface and battery level |
| `KP`, `DEADBAND` | How hard and how early the robot corrects toward the center |
| `ALPHA` | Smoothing strength (lower = smoother but slower to react) |
| `COOLDOWN_MS` | How long turn decisions are ignored after a turn |

## Possible improvements

- Gyro-based turns using the Zumo's onboard IMU, instead of timed spins
- Full PD/PID wall-following
- Mapping the maze and computing the shortest path on a second run

## License

MIT, see [LICENSE](LICENSE).
