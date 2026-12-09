# How to Run

## Requirements

- UCSD RoboCar with Raspberry Pi 5, OAK-D, LD06 LiDAR and VESC
- the course Docker container (`robocar-team13` on our car) with ROS 2 Jazzy and the course packages (`ucsd_robocar_hub2`, LD06 driver, DepthAI)
- PS4 controller, connected to the Pi **before** the container starts (otherwise `docker restart robocar-team13`)

## Build

```bash
docker start robocar-team13
docker exec -it robocar-team13 bash
source_ros2
cd /home/projects/ros2_ws/src
git clone https://github.com/UCSD-Silberman-Classes-and-Projects/UCSD-ECEMAE148-FALL_26-Final_Project-Team_13.git Slalomkings
cd /home/projects/ros2_ws
colcon build --packages-select slalom_interfaces slalom
source install/setup.bash
cd src/Slalomkings
```

The folder name `Slalomkings` is the one the start scripts expect.

## Start

```bash
bash car_scripts/start_all.sh          # prints "Controller OK" and "Kamera OK"
bash car_scripts/start_yolo.sh         # prints "YOLO OK" and "Fusion OK (/cones/ai)"
bash car_scripts/run_driver.sh CONFIG  # CONFIG is optional; triangle = start, circle = stop
bash car_scripts/stop_all.sh           # at the end
```

Stop the car with circle or L1, not with Ctrl+C while it drives. Outside the container, `vcgencmd get_throttled` should print `throttled=0x0` (no undervoltage). Logs are written to `/home/projects/logs/`.

## Course Configurations

| Course | CONFIG |
|---|---|
| standard slalom, yellow cones + pink | *(none)* |
| standard slalom, closer to the cones | `config/slalom-close.yaml` |
| blue cone at the start → full circle → slalom | `config/spin-early.yaml` |
| color slalom (yellow left, red right) + pink | `config/color-close.yaml` |
| blue circle + color slalom | `config/spin-color.yaml` |
| color slalom + circle around blue at the end + pink | `config/color-blue-final.yaml` |
| parameters from the GenAI tool | `genai.yaml` |

`config/spin.yaml`, `config/color.yaml` and `config/color-blue-final-close.yaml` are earlier or untested variants.

**Course layouts we used:** cones in a straight line, 1.5–2 m apart, pink cone after the last one, start about 1.5 m before the first cone. Color slalom: yellow, yellow, red, yellow, red, red, 1.8 m apart, blue 1.8 m after the last cone, pink 1.6 m after blue. For the gap test, remove one cone in the middle.

**GenAI parameters:** `genai.yaml` is generated on a laptop ([`genai/README.md`](../genai/README.md)). Copy it to the Pi (e.g. `scp`) and into the container (`docker cp genai.yaml robocar-team13:/home/projects/ros2_ws/src/Slalomkings/`), then run `run_driver.sh genai.yaml`.

## Simulator

Run in two terminals, both with the workspace sourced and the same domain ID (different from the car's, so the simulator never talks to the real car):

```bash
export ROS_DOMAIN_ID=42
source /home/projects/ros2_ws/install/setup.bash
ros2 run slalom sim                                       # terminal 1
ros2 run slalom driver --ros-args -p autostart:=true      # terminal 2
```

## Software Tests

```bash
cd /home/projects/ros2_ws
colcon test --packages-select slalom && colcon test-result --verbose
```

The tests run the driver against the simulator and check the watchdog, the stop button and the blue-cone circle.
