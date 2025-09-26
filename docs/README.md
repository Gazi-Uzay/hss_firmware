# hss_firmware Package

## Purpose
The `hss_firmware` package contains the embedded software for the ESP32 microcontroller. It is responsible for the real-time, low-level hardware control of the High-Speed Sentry (HSS) gimbal, sensors, and laser.

## Functionality
- **Real-Time Gimbal Control:** Implements the PID control loop for the stepper motors to precisely track pan and tilt angle commands. It subscribes to `/gimbal/firmware_cmd` (`hss_interfaces/GimbalCommand`) for angle or rate setpoints.
- **Sensor Data Publication:**
    - **IMU Data:** Reads the onboard IMU and publishes orientation, angular velocity, and acceleration data to the `/gimbal/imu` topic (`sensor_msgs/Imu`).
    - **Motor Position:** Publishes the current pan and tilt angles of the gimbal to the `/gimbal/motor_feedback` topic (`hss_interfaces/GimbalMotorFeedback`).
    - **System Status:** Publishes the overall status of the firmware (e.g., calibration state, errors) to the `/gimbal/status` topic (`hss_interfaces/GimbalStatus`).
- **Hardware I/O Management:**
    - **Emergency Stop:** Monitors a physical kill switch and publishes `true` to the `/op/emergency_stop` topic (`std_msgs/Bool`) when triggered.
    - **Laser Firing:** Provides the `/laser/fire` service (`hss_interfaces/FireCommand`) to control the activation of the laser engagement mechanism.
    - **Limit Switches:** Manages limit switch inputs for gimbal homing and to ensure safe operational limits.
- **micro-ROS Integration:** All communication with the higher-level ROS 2 system is handled through a `micro-ros-agent`.
