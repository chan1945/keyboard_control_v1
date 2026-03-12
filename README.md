# keyboard_control_v1

ROS 2 package for PX4 keyboard teleoperation.

## Package

- `keyboard_control_v1`


## Run

Simulation bridge launch:

```bash
ros2 launch keyboard_control_v1 keyboard_control_v1_bridge.launch.py
```

Real vehicle bridge launch:

```bash
ros2 launch keyboard_control_v1 keyboard_control_v1_real.launch.py
```

Keyboard teleop node:

```bash
ros2 run keyboard_control_v1 keyboard_control
```

Bridge node directly:

```bash
ros2 run keyboard_control_v1 cmd_vel_px4_bridge
```
