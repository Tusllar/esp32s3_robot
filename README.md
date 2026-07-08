# esp32_robot — ESP32-S3 motor + encoder bridge cho Radxa Q6A

Firmware điều khiển tầng thấp: đọc encoder, gửi odometry lên Radxa; nhận lệnh vận tốc, điều PWM motor.

## Kiến trúc

```
Radxa Q6A                              ESP32-S3
─────────                              ────────
Nav2 / teleop
    │ /cmd_vel (TwistStamped)
    ▼
micro_ros_agent ◄──── UART /dev/ttyACM0 ────► esp32_robot
    ▲                                              │
    │ /odom_raw (Odometry)                         ├── encoder (PCNT)
    └──────────────────────────────────────────────└── motor (PWM)
LiDAR + Cartographer (định vị chính trên Radxa)
```

| Hướng | Topic | Message |
|-------|-------|---------|
| Radxa → ESP32 | `cmd_vel`, `cmd_vel_nav` | `geometry_msgs/TwistStamped` |
| ESP32 → Radxa | `odom_raw` | `nav_msgs/Odometry` |

## Build & flash

```bash
cd esp32_robot
idf.py build flash monitor
```

Log boot: `AGV hello_world — RADXA 2-WAY BRIDGE`

## Radxa — chạy agent

```bash
source /opt/ros/jazzy/setup.bash
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0 -v6
```

## Kiểm tra

```bash
ros2 topic echo /odom_raw
ros2 topic pub /cmd_vel geometry_msgs/msg/TwistStamped "{header: {frame_id: 'base_link'}, twist: {linear: {x: 0.1}}}"
```

## Cấu hình

Sửa `main/robot_config.h`: GPIO, PPR, wheel base, tốc độ max, watchdog.

## Module

| File | Vai trò |
|------|---------|
| `esp32_robot_main.c` | micro-ROS: subscribe cmd_vel, publish odom_raw, PWM |
| `encoder_feedback.c` | Task đọc encoder 50 ms (duy nhất gọi PCNT) |
| `encoder_monitor.c` | Log debug encoder |
| `motor_control.c` | PWM + hướng motor |
| `esp32_serial_transport.c` | UART ↔ micro-ROS agent |

`robot_logic.c` — **không build** (PID/IMU/servo cũ, dự phòng).

## Test encoder (không micro-ROS)

`main/CMakeLists.txt` → `set(AGV_ENCODER_TEST_ONLY ON)`
