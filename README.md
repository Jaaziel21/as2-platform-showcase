# AS2 Platform: autonomous navigation for a quadruped robot

A complete autonomy stack for the Unitree AS2 robot dog, running in simulation: a walking policy trained with reinforcement learning, navigation, missions, automatic charging, layered safety and a web control panel.

![The robot patrolling a warehouse aisle in Isaac Sim](media/warehouse-patrol.gif)

> **This is a showcase. The source code is private.** This repository holds the demo, the design and the measured results. I am happy to walk through the code in a call.

**Built with:** Isaac Lab 3.0 · PPO (RSL-RL) · PyTorch · ROS 2 Humble · Nav2 · SLAM Toolbox · OpenCV ArUco · Python · React · TypeScript · three.js

## Results

Measured in a 4-hour continuous run in a simulated 32 × 54 m warehouse, with eight people and two forklifts that never step aside for the robot.

| What | Result |
|---|---|
| Patrol stops completed | **127 of 127** |
| Automatic charging cycles | **12**, with no human help |
| Falls | **0** |
| Collisions with shelves or walls | **0** |
| False "I am lost" alarms | **0** |
| Contacts while moving towards a person | 1, at 0.15 m/s and already braking (target: 0) |

People and forklifts also brushed against the robot 64 times, from the side or while it was braking. They follow fixed paths and ignore it, as a worst case.

## Demo

![Isaac Lab on the left, web control panel on the right](media/demo.gif)

Left: the robot walking in Isaac Lab. Right: the web panel controlling it. **[Watch the full video (69 s)](media/demo.mp4)**. Some parts are sped up 1.5× or 2×.

## The walking policy

The robot walks with a neural network I trained from scratch with PPO. It turns a velocity command into targets for the 12 leg motors, 50 times per second. The policy in the demo is the one described here.

| Training | |
|---|---|
| Simulator | Isaac Lab 3.0 with Newton (MuJoCo Warp) physics |
| Parallel robots | 4,096 |
| Experience | 295 million steps, about 68 days of robot time |
| Wall-clock time | **35 minutes on one NVIDIA A10G GPU** |
| Network | 3 hidden layers of 128 units, 48 inputs, 12 outputs |
| Inputs | Body velocity, gravity direction, velocity command, joint positions and speeds, last action |

### The problem: a policy that walks is not a policy that navigates

The usual recipe trains on uniformly random velocities. Nav2 does not ask for those. It often tells the robot to turn in place, or to creep the last few centimetres to a goal. Random commands almost never cover these cases, and ignoring a 0.1 m/s command costs the policy almost nothing.

### What I changed

1. **Commands shaped like Nav2's.** A share of the robots practise turning in place, and another share practise slow motion.
2. **Finer tracking rewards.** A second, narrower reward sits on top of the standard one, so small velocity errors matter too.
3. **Stepping rewarded while turning.** The standard step reward only looks at linear velocity, so it says nothing about turning in place.
4. **Clean standing.** Penalties for body height, hip spread, foot slip and moving when told to stand still.
5. **Variation for robustness.** Random body mass and centre of mass, sensor noise, varied starting poses and random pushes.

Items 1 to 3 are the main difference between the first version and the shipped policy. The fourth and fifth were in both.

![Velocity tracking error during training, first version and shipped policy](media/training-curves.png)

| Mean error at the end of training | First version | Shipped policy |
|---|---|---|
| Linear velocity | 0.087 m/s | **0.054 m/s** |
| Yaw rate | 0.135 rad/s | **0.108 rad/s** |

Each version is measured on its own training commands, and the shipped one practises more slow motion, so part of the gap comes from the commands themselves. The first version was stopped at iteration 2,240; the curves had already flattened. In the final training iterations, 99% of episodes ran their full 20 seconds without a fall, with pushes and exploration noise on.

### From training to the full system

- The policy file is checked by SHA-256 before it is loaded, so the robot only ever runs the exact policy that was tested.
- Speed is limited to the range the policy was trained on, at both ends of the link.
- Lying down on the charger and standing up are controlled joint motions, not learned ones. They worked 20 out of 20 times.

## How it fits together

```mermaid
flowchart LR
    subgraph SIM["Isaac Lab"]
        P["Walking policy (PPO)"]
        S["LiDAR, camera, battery"]
    end
    subgraph ROS["ROS 2"]
        B["Simulation bridge"]
        N["Nav2 and localization"]
        M["Missions and charging"]
        C["Collision monitor"]
        G["Safety gate"]
    end
    W["Web panel"]
    S --> B --> N
    M --> N --> C --> G --> B --> P
    W --> M
    W -- "driving and stop" --> G
```

Every velocity command goes through a single safety gate. A lifecycle manager starts everything in order and brings back any part that fails.

## What it does

- **Missions.** Named zones and patrols that pause, resume, retry and survive a crash of the mission software.
- **Self-charging.** It works out when it needs to charge from the battery level and the distance to the station, docks, lies down on the pad, and then resumes its mission.
- **Knows when it is lost.** It compares the LiDAR with the map. It detected 20 of 20 forced errors within 2.1 s. Seeing a wall marker gives it its position back.
- **Protects people.** Three braking zones around the robot react within 0.04 s.
- **Web panel.** Live 2D and 3D map, camera, manual driving, missions, health, user roles. The stop command was issued within 12 ms in 20 of 20 trials, with browser and robot on the same machine.
- **Tested.** 1,130 ROS tests and 57 web tests at the time of the web release, plus system tests that kill parts of the software while the robot walks.

| 3D map | Cockpit |
|---|---|
| ![3D map with the robot, zones and live LiDAR](media/web-map-3d.png) | ![Front camera and map side by side](media/web-cockpit.png) |
| **Missions** | **Health** |
| ![Mission list and history](media/web-missions.png) | ![State of the battery, computer and programs](media/web-health.png) |

<details>
<summary>The warehouse map, built by the robot with SLAM</summary>

98.6% of the mapped walls are within 10 cm of their true position. Dark blue: patrol zones. Light blue: markers. Orange: paths of people (dashed) and forklifts (solid).

<img src="media/warehouse-map.png" alt="Warehouse map with zones, markers and traffic paths" width="480">
</details>

## A bug worth telling

The first 4-hour run failed after two hours: on its sixth charge, the robot arrived at the pad at an angle and fell. The station lines the robot up using the wall behind the marker, but in the warehouse the marker sticks out 6 cm. That step made the wall look crooked, so the robot silently fell back to the marker alone, whose reading wobbles by up to 10°. Measuring the wall on both sides of the marker fixed it. The repeat run completed 12 charges without a fall.

## Limits

- Everything here is **simulation**. It has not run on a physical AS2.
- The policy was trained on flat ground and reads its body velocity directly from the simulator. A real robot would need to estimate it.
- The stop button is software. A physical robot also needs a hardware emergency stop.

## Rights and credits

© 2026. All rights reserved. The text, images and video are here to be viewed, not reused.

- Robot model: [Unitree Robotics](https://github.com/unitreerobotics/unitree_ros), BSD-3-Clause.
- Warehouse scene and forklift: *Simple Warehouse*, © NVIDIA Corporation, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The scene was extended with markers and a charging station.

This is an independent project, not affiliated with Unitree or NVIDIA.
