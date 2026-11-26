# Hi, I'm Kristina

Embedded engineer working on robotics sensor products — firmware on microcontrollers and embedded Linux on edge compute.

I bring up STM32 boards on Zephyr, write camera and sensor drivers, and build camera systems around NVIDIA Jetson — GMSL2, MIPI CSI-2, V4L2. The other half of the job is what comes after bring-up: factory test, provisioning, and getting prototypes to production. Right now I'm building an edge-AI camera module on the STM32N6 — GMSL cameras through the NPU and the hardware H.264 encoder — which is where the Zephyr patches below come from.

## Upstream work

My day job lives in private repos, but fixes that belong upstream go upstream.

Merged:
- [zephyr #126887](https://github.com/zephyrproject-rtos/zephyr/pull/126887) — `stm32_venc`: reuse free EWL chunk slots in the H.264 encoder
- [pycyphal #390](https://github.com/OpenCyphal/pycyphal/pull/390) — fix "Bad file descriptor" when closing the serial transport
- [imu_tools #226](https://github.com/CCNYRoboticsLab/imu_tools/pull/226) + [#228](https://github.com/CCNYRoboticsLab/imu_tools/pull/228) — fix invisible-arrow and stale-direction bugs in the IMU visual, with the humble backport

In review:
- Zephyr STM32 camera pipeline (DCMIPP): [#126938](https://github.com/zephyrproject-rtos/zephyr/pull/126938), [#127051](https://github.com/zephyrproject-rtos/zephyr/pull/127051), [#127071](https://github.com/zephyrproject-rtos/zephyr/pull/127071) — buffer handling, raw Bayer dumps, overrun recovery
- [zephyr #127063](https://github.com/zephyrproject-rtos/zephyr/pull/127063) — STM32N6: enable cache management by default
- [micro_ros_zephyr_module #163](https://github.com/micro-ROS/micro_ros_zephyr_module/pull/163) — serial transport fixes for jazzy

## My tools

C++20 · C · Python · Zephyr RTOS · Linux kernel drivers · CAN/CAN-FD · Cyphal · ROS 2 / micro-ROS · I2C · SPI · UART · RS-485 · GMSL2 · MIPI CSI-2 · V4L2 · TensorRT · J-Link

Find me on [LinkedIn](https://www.linkedin.com/in/kristina-kisiuk).
