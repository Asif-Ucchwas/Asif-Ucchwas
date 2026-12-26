<h1 align="center">Md Asifuzzaman</h1>
<h3 align="center">
I build and test robotics software: motion planning, controls, perception,<br>
and the embedded and cloud systems underneath.
</h3>

<p align="center">
M.E.S. Electrical &amp; Electronics Engineering, Lamar University (2026)<br>
Volunteer researcher, Robotics &amp; Intelligent Control Systems Lab, Lamar University<br>
Beaumont, TX · open to relocating anywhere in the US
</p>

<p align="center">
<a href="mailto:asifuzzamanucchwas@gmail.com">Email</a> ·
<a href="https://linkedin.com/in/masifuzzaman">LinkedIn</a> ·
<a href="https://orcid.org/0009-0004-4490-8173">ORCID</a> ·
Portfolio: <a href="https://asif-ucchwas.github.io/">Motion Planning</a> |
<a href="https://asif-ucchwas.github.io/controls/">Controls</a> |
<a href="https://asif-ucchwas.github.io/embedded/">Embedded Validation</a>
</p>

<div align="center">

| **17** | **52,070** | **34,560** | **400 / 0** |
|:---:|:---:|:---:|:---:|
| Projects | Planner benchmark runs | Controller Monte Carlo runs | Reeds-Shepp cross-checks / mismatches |

</div>

---

## The short version

My master's thesis planner looked like a clear win. Then I tested it again with a stricter collision check and stronger baselines, and most of the win disappeared. I withdrew my original headline numbers and published the new ones.

That is how I work now: build it, try to break it, and report what I measured, including the results that go against me.

There are 17 projects below. Twelve have a dev log that shows what broke and how I fixed it. Almost everything is simulation unless I say it ran on hardware.

---

## Start with these four

### [TrackLoop](https://github.com/Asif-Ucchwas/trackloop): which path-tracking controller should you trust?

Pure Pursuit, Stanley, LQR and linear MPC on a car model, with stability analysis and system identification.

- At 20 m/s, mean RMS lateral error: **LQR 0.045 m, MPC 0.054 m**, Stanley 0.198 m, Pure Pursuit 0.257 m
- Predicted stability limits matched the simulation in **38 of 38** runs
- 373 tests with CI
- **What went against me:** in parking, simple Pure Pursuit beat LQR and MPC, and I have not found out why
- **Limit:** simulation with placeholder vehicle parameters

![Road benchmark: lateral error per controller and speed](https://raw.githubusercontent.com/Asif-Ucchwas/trackloop/main/docs/figures/benchmark_road.png)

### [Rover + ROSPug](https://github.com/Asif-Ucchwas/rover-rospug): planning with the robot's real shape

A C++17 planner for a 1120 x 810 mm rover that has to fit through real doors, plus people tracking and speed control. *In progress.*

- **0 missed collisions** in 10,000 random poses checked against brute force
- Finds a path through **0.85 m** doors; planning with a simple circle needs about 1.35 m
- Solves **51 of 56** reachable corridor trips, every path collision-free
- 0 collisions in 8 tests with a person stepping out in front of the rover
- 21 C++ tests with CI, and a Gazebo model of the building
- **Limit:** simulation only, with placeholder corridor sizes. The Nav2 plugin and the real rover are next

### [WireLink-CI](https://github.com/Asif-Ucchwas/wirelink-ci): a protocol tested over a real cable

A raw Ethernet protocol in C, tested by a Jenkins pipeline between a PC and a Jetson Nano. *Real hardware.*

- I unplugged the cable during a 60,000-frame run. The receiver counted **exactly 11,919 lost frames**, with no CRC errors or duplicates
- I broke one digit of the CRC on purpose. Only **1 of 129** checks caught it, which shows why a known-answer test matters
- **Limit:** my own protocol, one cable, on a lab bench

### [Thesis planner, re-tested](https://github.com/Asif-Ucchwas/hybrid-a-star-rrtstar-path-planning): A\*-guided corridor RRT\*

- Solves **100 of 130** maps against **49** for plain RRT\* at the same budget, using an exact collision check
- Only **0.4–1.2% shorter** than Theta\* with path tightening, at 6.5–33.7x the planning time. Theta\* also solves more maps (128)
- The old collision check let **73–100%** of its paths clip an obstacle
- A neural network that draws the corridor gave paths 0.2–0.7% shorter, but was slower and failed to generalize to mazes
- The three planners also run as ROS 2 nodes in Gazebo. The Kalman filter cuts position error by **39.8%** on synthetic data
- [Thesis on ProQuest](https://www.proquest.com/dissertations-theses/obstacle-avoidance-optimal-path-planning/docview/32699575)

![One map, three planners and the exact shortest path](https://raw.githubusercontent.com/Asif-Ucchwas/hybrid-a-star-rrtstar-path-planning/main/assets/readme/example_map.png)

---

## Planning and navigation

| Project | What it does | Result | Limit |
|---|---|---|---|
| [MultiPlan](https://github.com/Asif-Ucchwas/multiplan) | Dubins and all 48 Reeds-Shepp curves, RRT\*, multi-agent deadlock detection, task allocation | 400 of 400 checks matched an independent reference | Too slow for 50x50 maps; agents avoid conflicts by waiting, not re-routing |
| [Percept-Nav](https://github.com/Asif-Ucchwas/percept-nav) | Camera-LiDAR fusion, SLAM and a custom C++ Nav2 costmap plugin | No collisions detected in simulation with up to 8 moving obstacles | The plugin marks an area around the robot, not each obstacle's position; Nav2's standard LiDAR layers also see the obstacles |
| [Martian Autonomy](https://github.com/Asif-Ucchwas/martian_autonomy) | NASA Space Apps 2026, solo entry: road routes to Mars landing sites on NASA terrain data. [Live app](https://asif-ucchwas.github.io/martian_autonomy/) | 17 sites, two loops of 18,499 km and 18,772 km | Hackathon build; the last 0.3–3 km to each site is not slope-checked |

## Robot learning

| Project | What it does | Result | Limit |
|---|---|---|---|
| [Isaac Lab scaling benchmark](https://github.com/Asif-Ucchwas/isaaclab-scaling-benchmark) | How many robots should train in parallel on one RTX 5080? | 8,192 was the best trade-off. 16,384 had the highest reward but reached easier terrain | One task, 20-minute budget |
| [Isaac Lab rover navigation](https://github.com/Asif-Ucchwas/isaaclab-rover-nav) | A car-like rover: a learned policy next to a C++ Hybrid A\* planner | Planner solved all 400 layouts; the learned policy reached 95% success in training | Not yet compared on the same maps |
| [ImagineDrive](https://github.com/Asif-Ucchwas/imaginedrive) | Learning-based driving planner, in progress. First step: reproduce TransFuser on NAVSIM | Official models score 83.87 on my setup (84.0 published); my own training scores 82.53 | The 1.3-point gap is not explained yet |

![ANYmal-D walking on rough terrain, trained with 8,192 parallel robots](https://raw.githubusercontent.com/Asif-Ucchwas/isaaclab-scaling-benchmark/main/media/anymal_d_preview.gif)

## Controls, embedded and infrastructure

| Project | What it does | Result | Limit |
|---|---|---|---|
| [ControlLoop-RT](https://github.com/Asif-Ucchwas/controlloop-rt) | PD, feedforward and MPC on a motor model, plus a 1 kHz Zephyr task with safety checks | 600 trials, no single winner. Sensor voting flagged 200 of 200 faulty samples; a new safe state cut final drift from 0.48 rad to zero | Simulated clock, so no real timing jitter |
| [CAN-Net](https://github.com/Asif-Ucchwas/can-net) | CAN, DBC and J1939 stack, with Zephyr linked to Linux CAN | 360 benchmark trials, 35 tests, CI | Virtual CAN bus, not real wiring |
| [TelemOps](https://github.com/Asif-Ucchwas/telemops) | CAN data to Postgres and Grafana with Docker, Kubernetes and Terraform | No frame loss up to about 5,200 frames/s; ceiling near 9,700 | Simulated signals, one-node cluster |
| [HIL-Bench](https://github.com/Asif-Ucchwas/hil-bench) | Do fault-injection results from simulation hold on hardware? | Stage 1 done: 19 fault classes and a written test protocol | No firmware or results yet |
| [portfolio-agent](https://github.com/Asif-Ucchwas/portfolio-agent) | A Claude API agent that reads benchmark files and GitHub issues, then drafts reports | Both tools checked on real data | Small, single-user tool |

## Where it started

| Project | What it was |
|---|---|
| [IoT transmission-line fault detection](https://github.com/Asif-Ucchwas/iot-transmission-line-fault-detection) | ESP8266 hardware that detects three-phase line faults and reports over Wi-Fi. Co-authored paper, [IJSRP, July 2023](http://dx.doi.org/10.29322/IJSRP.13.07.2023.p13921) |
| [Smartphone-controlled surveillance robot](https://github.com/Asif-Ucchwas/smartphone-controlled-surveillance-robot) | Arduino and Bluetooth robot. Team project, 3rd place, Private University Project Competition, Bangladesh, 2016 |

---

## What the dev logs taught me

- **Check the checker.** My thesis collision test missed corners between sample points, and that changed which planner looked best. ([log](https://github.com/Asif-Ucchwas/hybrid-a-star-rrtstar-path-planning/blob/main/docs/DEVLOG.md))
- **Test at more than one budget.** My RRT\* got worse with more search, which should not happen. That exposed two real bugs. ([log](https://github.com/Asif-Ucchwas/multiplan/blob/main/DEVLOG.md))
- **Cutting power is not stopping.** A motor kept coasting 0.48 rad after a fault, so I changed the safe state to hold position. ([log](https://github.com/Asif-Ucchwas/controlloop-rt/blob/main/DEVLOG.md))
- **Measure where the loss happens.** Counting frames on the bus proved the bottleneck was my own receive loop, not the database. ([log](https://github.com/Asif-Ucchwas/telemops/blob/main/DEVLOG.md))
- **Write down wrong guesses.** I expected softer tires to push more runs past the grip limit. The data showed fewer. ([log](https://github.com/Asif-Ucchwas/trackloop/blob/main/DEVLOG.md))

---

## Tools I have used

<details>
<summary><b>Planning, perception and estimation</b></summary>
<br>

A\*, Theta\*, RRT\*, BIT\*, Hybrid A\*, SE(2) lattice, Dubins, Reeds-Shepp, behavior trees (py_trees), task allocation (MILP, Hungarian) · OpenCV, camera-LiDAR fusion, SLAM Toolbox, AMCL, Kalman filter

</details>

<details>
<summary><b>Controls</b></summary>
<br>

PD/PID, feedforward, Pure Pursuit, Stanley, LQR, MPC (OSQP, do-mpc/CasADi), gain and phase margins, system identification

</details>

<details>
<summary><b>Robotics and learning</b></summary>
<br>

ROS 2 Jazzy, Nav2, Gazebo Harmonic, TF2 · Isaac Lab, Isaac Sim, PPO (RSL-RL), PyTorch, multi-GPU training

</details>

<details>
<summary><b>Embedded and networking</b></summary>
<br>

C, Zephyr RTOS, SocketCAN, J1939, DBC, raw Ethernet, Jetson Nano, ESP8266, Arduino

</details>

<details>
<summary><b>Software, testing and cloud</b></summary>
<br>

Python, C++, Bash · pytest, GoogleTest, CMake, SCons, GitHub Actions, Jenkins · Docker, Kubernetes (minikube), Terraform, Postgres, Grafana

</details>

---

## Also from me

**[The Robotics Workstation Handbook](https://asif-ucchwas.github.io/handbook/)**: a free 54-page guide from a Windows PC to an Ubuntu workstation with Docker, ROS 2, Nav2, Gazebo and Isaac Sim.

<p align="center"><i>If a number here interests you, open the repo. If it looks too good, read the dev log.</i></p>
