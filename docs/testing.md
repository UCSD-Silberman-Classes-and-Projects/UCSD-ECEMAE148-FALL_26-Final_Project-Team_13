# Testing

We recorded rosbags of every test session and replayed them offline to find the causes of failures. The results of all courses are in the [README](../README.md#results).

## Distance Problem: Pink Cone

In one run the car drove into the pink cone. Replaying the rosbags showed that camera and LiDAR gave different distances to the same cone. Our first fusion combined both values, but the camera distance is only estimated from the height of the bounding box and was often wrong. With the wrong distance the car misjudged where the cones were.

**Fix:** we separated the sensors. The camera now only gives the color and the direction of a cone; the fusion takes the distance from the LiDAR cluster in that direction and uses the camera distance only as a fallback. On the hardware side we mounted the LiDAR lower and tilted it down so that its beam reliably hits our 17 cm cones.

## Light and Color

| Problem | Measure |
|---|---|
| afternoon sun: yellow looks greenish | wider yellow color range (OpenCV) |
| pink and red mixed up | pink only counts after `pink_after` cones |
| ghost cones after a pass | stricter camera–LiDAR matching |
| dusk: YOLO misses the next cone | later tests scheduled before about 4 pm – still open |
