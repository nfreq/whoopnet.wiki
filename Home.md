# Whoopnet
Whoopnet enables tiny FPV drones to operate autonomously by leveraging offboard neural networks. It facilitates the processing of raw visual and inertial data while providing the interface to deliver RC flight commands for classical and ai driven control.

While compatible with any unmodified FPV multirotor that supports ELRS, HDZero and Betaflight, the project focuses on targeting sub-25-gram vehicles and advancing capabilities via offboard compute.

This flexibility allows a 20g robot to have a 20kg brain.

Read the [docs](https://github.com/nfreq/whoopnet/wiki).
___
### Goals:
* Stable State Estimation with VINS (Visual-Inertial Navigation)
* Reproduce [Deep Drone Acrobatics](https://arxiv.org/pdf/2006.05768) with a **tiny whoop** and off-board compute.
___
<div align="center">
  <img src="https://github.com/user-attachments/assets/414608c7-fce0-4ee1-b526-d78d7cb91b39" alt="whoopnet_hw" width="30%" style="display:inline-block;">
  <img src="https://github.com/user-attachments/assets/0b8ead3e-dcb9-4141-bffe-6c3b835faf4a" alt="whoopnet_hw" width="45%" style="display:inline-block;">
</div>
<div align="center">
  <img src="https://github.com/user-attachments/assets/7331890b-623d-4bba-9e12-3f2614ad0907" alt="whoopnet_hw" width="80%" style="display:inline-block;"> 
</div>

### Challenges:
* Un-syncronized Camera and IMU feeds
* Low Frequency IMU (~100hz)
* Rolling Shutter Camera
* ELRS Telemetry Bandwidth
* Noise
* Murphy

### Strategy
* Betaflight for high performance flight control
* Betaflight Modifications:
  1. Telemetry: Disable Existing Telemetry. Send raw IMU CRSF telemetry packets @ ~100hz (include FC RTC timestamp)
  2. OSD: Increase OSD Refresh Rate to 30hz and send FC RTC timestamp (data intake will extract via OCR)
* ELRS v3 F1000HZ to support the new telemetry bandwidth requirements
* HDZero Video System (low and **fixed** latency)
* ROS2 timestamps in IMU and Camera topics will use FC RTC timestamp to keep the data as synchronized as possible



### Hardware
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

#### RC Handset
- For Manual Flight Control and Expert Pilot Training
- [Boxer Radio Transmitter](https://www.radiomasterrc.com/products/boxer-radio-controller-m2)
- [SquidStick](https://elrsquidstick.com/) ELRS RX To Gamepad (for wireless experience) OR use Boxer Radio USB Gamepad Mode