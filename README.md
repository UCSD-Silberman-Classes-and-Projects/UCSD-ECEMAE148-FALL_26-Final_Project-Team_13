# <div align="center">Slalomkings – Autonomous Color Cone Slalom</div>
#### <div align="center">UC San Diego · ECE/MAE 148 · Fall 2026 · Team 13</div>

<p align="center"><img src="docs/media/car.jpg" width="560" alt="Our car"></p>

**Team:** Yilin Hu (CSE) · Alvin L (ECE) · Harouna C (MAE) · Maximilian P (MAE)

## Overview

We developed an autonomous RC car that navigates a cone slalom. In the standard mode it passes yellow cones on alternating sides; in color mode the color decides the side (yellow → left, red → right). A blue cone triggers a circle, and the car stops in front of a pink cone. Our own YOLO11n model runs on the OAK-D camera and gives the color and direction of each cone, the LiDAR provides the main distance estimate, and a tracker keeps the cone positions after they leave the camera view. The car does not need to know the color sequence; only the number of cones before the pink stop (`pink_after`) is set per course. Everything runs in ROS 2 Jazzy on a Raspberry Pi 5. We also designed and 3D-printed 12 custom parts to mount the sensors and electronics on the car.

## Goals

| Goal | Type | Status |
|---|---|---|
| Yellow slalom, alternating sides | must have | done |
| Stop at the pink cone | must have | done |
| Own AI model on the OAK-D | must have (course) | done |
| Camera and LiDAR in the driving loop | must have (course) | done |
| Generative AI in the system | must have (course) | done |
| Stop on loss of cone data or when the stop button is pressed | must have (course) | done |
| Orange cone = pass on the right | nice to have | changed into the yellow/red color slalom (no labeled orange images) |
| Red/blue cone walls for orientation | nice to have | dropped, cone tracking with the LiDAR replaced them |
| Color slalom, blue-cone circles, course with a gap | added | see results |

## Demonstrations

**Video 1 – Yellow slalom.** Yellow cones on alternating sides, stop at pink.

<p align="center"><a href="https://drive.google.com/file/d/1WsWA_njrW1ZI4itm56Oxijach2kqBJu0/view?usp=sharing"><img src="docs/media/course_yellow.png" width="460" alt="Video 1: yellow slalom"></a></p>
<p align="center"><a href="https://drive.google.com/file/d/1WsWA_njrW1ZI4itm56Oxijach2kqBJu0/view?usp=sharing">▶ Watch video 1</a></p>

**Video 2 – Course with a gap.** One yellow cone in the middle removed (4 m gap). The car keeps alternating sides and stops at pink.

<p align="center"><a href="VIDEO2_LINK"><img src="docs/media/course_gap.png" width="460" alt="Video 2: course with a gap"></a></p>
<p align="center"><a href="VIDEO2_LINK">▶ Watch video 2</a></p>

**Video 3 – Blue circle + yellow slalom.** One full circle in front of the blue cone, then the slalom, stop at pink.

<p align="center"><a href="https://drive.google.com/file/d/19JNcISQ8BURgwbFUJEMHLwaBRskXzass/view?usp=sharing"><img src="docs/media/course_video1.png" width="460" alt="Video 3: blue circle and yellow slalom"></a></p>
<p align="center"><a href="https://drive.google.com/file/d/19JNcISQ8BURgwbFUJEMHLwaBRskXzass/view?usp=sharing">▶ Watch video 3</a></p>

**Video 4 – Color slalom + circle around blue.** Yellow → left, red → right, same color twice → straight; circle around the blue cone, stop at pink.

<p align="center"><a href="https://drive.google.com/file/d/1wwi1lX77k63v7i7_q1bb0GIpTTr7Onzn/view?usp=sharing"><img src="docs/media/course_video2.png" width="460" alt="Video 4: color slalom and circle around blue"></a></p>
<p align="center"><a href="https://drive.google.com/file/d/1wwi1lX77k63v7i7_q1bb0GIpTTr7Onzn/view?usp=sharing">▶ Watch video 4</a></p>

## Results

| Course | Successful runs | Success rate |
|---|---|---|
| 6 yellow cones + pink | 37/45 | 82 % |
| Color slalom (yellow and red) + pink | 18/20 | 90 % |
| Blue circle + yellow slalom + pink | 13/15 | 87 % |
| Combined color slalom and blue-circle maneuver | 16/20 | 80 % |
| Course with a 4 m gap | 3/3 | 100 % |

A run counts as successful if the car completed all required maneuvers, passed every cone on the correct side without touching it, and stopped in front of the pink cone.

We trained our YOLO11n model on 452 self-labeled images. It reached a validation mAP@50 of 0.949 and runs at about 11 Hz on the OAK-D.

## Challenges

- **Camera and LiDAR distances disagreed:** our first fusion combined the camera distance (estimated from the box height) with the LiDAR distance. The camera value was often wrong, so the car misjudged the cones and once drove into the pink cone. Fix: each sensor got one job, the camera gives color and direction, the LiDAR gives the distance. We also mounted the LiDAR lower and tilted it down so that its beam reliably hits the 17 cm cones.
- **YOLO on the Pi CPU** was unstable while driving (undervoltage, crashes) → moved to the OAK-D.
- **Light:** after YOLO missed cones at dusk, we scheduled later tests before about 4 pm; driving in low light is still a limitation.

## Gantt Chart and Lessons Learned

<p align="center"><img src="docs/media/gantt.png" width="860" alt="Gantt chart"></p>
<p align="center"><sub>Planned (orange) vs. actual (blue) work over the three project weeks</sub></p>

- The LiDAR work moved from detecting cone walls to distance estimation and cone tracking.
- Running YOLO on the car was delayed by the power problems on the Pi.
- The extra maneuvers started earlier than planned, once the standard slalom was reliable.

**Lessons learned:** plan time for debugging on the car; use the camera for color and bearing and the LiDAR for distance; record rosbags of every test, because most bugs were found by replaying them; and remember that mechanics affect software (the LiDAR height decided whether it saw the cones at all).

## If We Had Another Week

- **Live parameter changes:** Today every change of a setting needs a stop and a restart of the driver. We would send a new sentence during the run, e.g. "faster" or "switch to color mode", and update the ROS 2 parameters while the car is driving.
- **Speed optimization:** We would raise the throttle step by step from 0.3, adapt the look-ahead distance to the speed, and slow down only in tight turns. The goal is the fastest run that still passes every cone.
- **Driving in any light:** We would add training images from afternoon sun and dusk, set a fixed camera exposure instead of auto exposure, and mount a lamp on the front of the car so that it can also drive in the dark.

## Documentation

| Document | Content |
|---|---|
| [Custom parts](docs/hardware.md) | the 12 parts we designed |
| [Software](docs/software.md) | ROS 2 nodes, cone detection, generative AI |
| [Testing](docs/testing.md) | distance problem and light problems |
| [How to run](docs/how_to_run.md) | setup, start, course configurations, simulator |

## Acknowledgements

Thanks to Professor Silberman and our TAs and tutors. We used AI assistants (Claude, ChatGPT) for parts of the code and this documentation; the reported results come from our driving tests, model validation and software tests.

