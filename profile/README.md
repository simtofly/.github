<div align="center">

# SimToFly

**From Simulation to Flight**

Step-by-step tutorials for ArduPilot drones with ROS2, starting in simulation

[**Open the tutorials**](https://simtofly.github.io/simtofly-guide/) • [Code](https://github.com/simtofly/simtofly-ros2) • [Ask a question](https://github.com/simtofly/simtofly-guide/issues)

<a href="https://youtu.be/1zVx3vvcC4A"><img src="https://raw.githubusercontent.com/simtofly/simtofly-guide/main/docs/images/simtofly_ros2_mission_video.png" alt="Video: a simulated ArduPilot drone flies a mission from ROS2, shown in RViz" width="720"></a>

</div>

Fly a simulated drone with your own Python code, then three drones together. You need a computer with Ubuntu 22.04, but no drone and no earlier ROS or ArduPilot experience.

## Where to start

| You want to | Go to |
|---|---|
| Start from zero | [Phase 1: ArduPilot SITL and Gazebo](https://simtofly.github.io/simtofly-guide/phase-1-simulation/) |
| Control a drone from ROS2 | [Phase 2: ROS2 and MAVROS](https://simtofly.github.io/simtofly-guide/phase-2-ros2/) |
| Fly several drones | [Multi-Drone: three drones and a leader-follower formation](https://simtofly.github.io/simtofly-guide/multi-drone/) |
| Fix a drone that arms but stays on the ground | [Drone arms but won't take off](https://simtofly.github.io/simtofly-guide/troubleshooting/drone-arms-but-wont-take-off/) |
| Fix a MAVROS connection | [MAVROS shows connected: false](https://simtofly.github.io/simtofly-guide/troubleshooting/mavros-connected-false/) |

## Repositories

| Repository | What is inside |
|---|---|
| [simtofly-guide](https://github.com/simtofly/simtofly-guide) | The tutorials, with commands, code and screenshots |
| [simtofly-ros2](https://github.com/simtofly/simtofly-ros2) | The finished ROS2 packages from the tutorials. The code is flown in simulation on every change to `main`. |

## Status

| Part | Status |
|---|---|
| Phase 1: Simulation | Complete |
| Phase 2: ROS2 and MAVROS | Complete |
| Multi-Drone | Complete |
| Phase 3: Raspberry Pi companion computer | Planned |
| Phase 4: Real drone | Planned |

Everything published so far is tested in simulation only, not on a real drone.

**Used:** Ubuntu 22.04, ArduPilot Copter 4.5.7, MAVProxy, Gazebo Harmonic, ROS2 Humble, MAVROS, RViz, Python

## Contribute

Found a mistake or got stuck? [Open an issue](https://github.com/simtofly/simtofly-guide/issues). To improve a page, read the [contributing guide](https://github.com/simtofly/simtofly-guide/blob/main/CONTRIBUTING.md) first.

Built with [ArduPilot](https://ardupilot.org/), [ROS2](https://docs.ros.org/), [MAVROS](https://github.com/mavlink/mavros) and [Gazebo](https://gazebosim.org/). Open source under the MIT License.

Created by [Sidharth Mohan Nair](https://github.com/sidharthmohannair).
