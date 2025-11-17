# PX4-Drone-Sensor-Fusion-simulation
A ROS2 package with a node that uses PX4 to simulate a drone with a forward-facing camera. This node computes optical flow from the camera, fuses it with barometer pressure readings to estimate height, and publishes the estimated height to a ROS2 topic. Additionally, a service to toggle the height estimation output on and off is implemented.
