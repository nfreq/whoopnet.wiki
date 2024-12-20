# Whoopnet

Whoopnet transforms standard FPV drones into an autonomous vehicle by harnessing off-board neural networks that process raw visual and inertial data and output RC flight commands.

While compatible with any unmodified FPV multirotor that supports ELRS, HDZero and Betaflight, the project focuses on targeting sub-25-gram vehicles and advancing offboard compute capabilities to enable AI-driven models and autonomous software.

This flexibility allows your 20-gram robot to leverage a 20-kilogram brain, depending on your edge compute requirements, enabling scalable computational power for advanced tasks and experimentation.

## Goal:
* Reproduce [Deep Drone Acrobatics](https://arxiv.org/pdf/2006.05768) with a **tiny whoop**.

## Challenges:
* Un-syncronized Camera and IMU feeds
* Low Frequency IMU (~100hz)
* Rolling Shutter Camera
* ELRS Telemetry Bandwidth
* Noise
* Murphy

## Strategy
* Betaflight for high performance flight control
* Betaflight Modifications:
  1. Telemetry: Disable Existing Telemetry. Send raw IMU CRSF telemetry packets @ ~100hz (include FC RTC timestamp)
  2. OSD: Increase OSD Refresh Rate to 30hz and send FC RTC timestamp (data intake will extract via OCR)
* ELRS v3 F1000HZ to support the new telemetry bandwidth requirements
* HDZero Video System (low and **fixed** latency)
* ROS2 timestamps in IMU and Camera topics will use FC RTC timestamp to keep the data as synchronized as possible



## Hardware
#### FPV Multirotors
- Any multirotor with ELRS, Betaflight, HDZero and a VRX that has HDMI OUT
- 65mm class (sub-25-gram) multirotors:  
  - **Mobula6 HDZero ECO 2024**  
  - **Mobula6 Freestyle HD**
- 3.5" class (sub-250-gram) multirotors:  
  - **Crux35 HDZero**

#### ELRS Transmitter(s)
- Used for remote communication and control with "high-speed" telemetry.  
- Example: **BETAFPV 2.4GHZ 1W Micro RF Module (Supports CRSF over USB)**

#### VRX with HDMI Output
- A video receiver capable of streaming real-time FPV video feed through an HDMI interface.  
- HDZero VRX (HDZero Monitor, VRX Module or Goggles) /w HDMI Output**

#### Video Capture Device
- USB HDMI Capture device that supports 1280x720 @ 30HZ

#### ELRS Receiver to USB Gamepad (Alternatively direct with any USB gamepad)
- ELRS RX to a USB gamepad for RC mixing (e.g. manual control, ai control, mixed)
- [SquidStick](https://elrsquidstick.com/)  

#### RC Handset
- For Manual Flight Control and Expert Pilot Training
- [Boxer Radio Transmitter](https://www.radiomasterrc.com/products/boxer-radio-controller-m2)

#### FPV Goggles (Optional)
- For Manual Flight Feedback and Expert Pilot Training
- Examples: HDZero Goggles