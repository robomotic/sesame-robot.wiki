# Objective
We want to be able to learn locomotion primitives on the Sesame robot following the OAK architecture on very affordable hardware platform.


# What is OAK
OaK / OAK (by Turing Award winning Professor, Richard Sutton) is an agent architecture for lifelong, continual learning: an agent turns raw observations into predictive knowledge (many GVFs — General Value Functions) and uses temporally-extended actions (Options) plus learned models + planning to behave robustly in changing worlds. It’s promising for real-world systems where adaptation, multi-timescale forecasting, and safe proactive control matter — but it’s still early: key gaps are “what to predict” automation, deep off-policy stability, and continual learning/forgetting.

# Implementation
We want to learn motion in real team via inertial sensor (no optical tracking), since the main board which is an ESP32 is a small MCU we wil rely on an external processor to run the RL algorithms.

The protocol chosen for now is the ESP-NOW which is a low overhead proprietary protocol with good latency vs throughput for our use case.
We have considered also: Lora, Sigfox, Bluetooth, Wifi but those protocols are too heavy and do not provide good real time performance.

# Bill of Material
* The standard Sesame robot
* A USB receiver: like [this](https://thepihut.com/products/esp32-c6-mini-development-board) or [this](https://thepihut.com/products/atom-lite-esp32-development-kit)
* The inertial sensor an MPU6050: [this](https://thepihut.com/products/6-dof-sensor-mpu6050) maybe other ones are cheaper...
* A power cable to tether the robot for long running sessions of training: technically it will continue to learn forever but this will be in phase 2

# Optionals

Spring legs: we are working on modified legs that have a spring which introduces non-linear dynamics which should be harder to learn, for now we have 3 possible designs we are considering mechanically.

An ESP-32 debug board like this one with a touch [screen](https://www.lcdwiki.com/2.8inch_ESP32-32E_Display) with support of ESP-NOW it should be possible to see the live stream of data and some simple debugging. 

# Simulators
Although we are not interested in sim2real approaches is still of interest comparing what the robot would have learned in a simulated scenario vs the real world and see how transferability is affected.

The go to platform for that is the Nvidia ISAAC simulator and Lab however they require expensive GPU machines which either you have to build locally or rent on the cloud on [Brev](https://developer.nvidia.com/brev).

Requirements: [local PC](https://docs.isaacsim.omniverse.nvidia.com/5.1.0/installation/requirements.html)
Those platforms requires either a MuJOCO or URDF format which we have to produce.

## UDRF editors
[URDF Creator](https://lever-robotics.github.io/URDF_creator/)
[Robot Viewer](https://viewer.robotsfan.com/)

[UDRF Studio](https://urdf.d-robotics.cc/)