# Software

ROS 2 Jazzy in the course Docker container on the Pi. Our code: package `slalom` (nodes) and `slalom_interfaces` (messages `Cone`, `ConeArray`).

| Node | Function |
|---|---|
| `oak_ai` | YOLO11n on the OAK-D → `/cones/ai` |
| `fusion` | camera cones + LiDAR clusters → tracked cones `/cones/fused` |
| `driver` | state machine + pure pursuit → `/cmd_vel` |
| `detector` | first OpenCV detector |
| `sim` | 2D simulator for testing without the car |
| `save_images` | saves camera frames for labeling |

## Perception

**OpenCV (first version):** HSV color masks, rows of cones split into single cones at the valleys of each blob, distance from the box height.

<p align="center"><img src="media/opencv_frame.png" width="300"> <img src="media/opencv_masks.png" width="300"> <img src="media/opencv_boxes.png" width="300"></p>

**YOLO11n (final):**

| | |
|---|---|
| Model | YOLO11n, trained from scratch |
| Epochs | 250 |
| Dataset | 452 labeled images from our course |
| Classes | yellow, red, blue, pink |
| Input size | 416 × 416 |
| Validation mAP@50 | 0.949 |
| Deployment | OAK-D (blob made with the Luxonis YOLO conversion tool), about 11 Hz |

We drove the course with the controller, saved camera frames with our `save_images` node, and labeled every cone by color. The train/validation split and training plots are not included in this repository. On the Pi CPU the model took about 70 ms per frame, and the Pi was unstable while driving (undervoltage warnings, three crashes), so we moved inference to the OAK-D. Known limitations: in afternoon sun yellow looks greenish and pink can be classified as red, blue cones are detected only from 2–3 m, and at dusk the model often misses the next cone. Model files and export details: [`models/`](../models).

## Safety

If no cone data arrives for 0.5 s, or circle or L1 is pressed, the driver stops the car. We tested this on the car by stopping the fusion node during a run. The software watchdog does not cover a complete Raspberry Pi failure.

## Generative AI

An LLM (Gemini) turns a sentence into the parameter file the driver reads at start; it never sends drive commands. Only seven parameters are accepted, and every value is checked and clamped to a range (e.g. throttle 0.27–0.40). This limits what the LLM can change, but a valid parameter set is not automatically safe in every situation.

| Sentence | Parameter change | Result on the car |
|---|---|---|
| "Pass the first cone on the right side." | `first_side_left`: true → false | mirrored slalom |
| "A bit slower." | `throttle`: 0.30 → 0.25 | 2/2 runs, but the motor stuttered → lower limit raised to 0.27 |

Setup and the full parameter table: [`genai/README.md`](../genai/README.md).
