# Calibration

The calibration process include:
* Static Camera Intrinsic Calibration
* Static IMU Allan Variance Calculations
* Dynamic Camera+IMU Extrinsic Calibration 

## Before we start

* Note, since we are using ROS2, but want to utilize the excellent calibration software [Kalibr](https://github.com/ethz-asl/kalibr) which currently requires ROS1, [setup kalibr docker env](https://github.com/ethz-asl/kalibr/wiki/ROS2-Calibration-Using-Kalibr).

* install [Allan Variance ROS](https://github.com/ori-drs/allan_variance_ros) in kalibr docker container
* Commit Docker container changes for future use.

### [Foxglove Studio](https://foxglove.dev/download) with [ROS Foxglove Bridge](https://docs.foxglove.dev/docs/connecting-to-data/ros-foxglove-bridge/)


```ros2 launch foxglove_bridge foxglove_bridge_launch.xml```


```
#record raw camera frames and imu data to a bag file
ros2 bag record --output ros2bag_calib_cam-30fps_imu-94hz topics /drone/camera_raw /drone_imu

#playback recorded bag file
ros2 bag play ros2bag_calib_cam-30fps_imu-94hz/

#convert to ROS1 format for Kalibr
rosbags-convert --src ros2bag_calib_cam-30fps_imu-94hz/ --dst calib_cam-30fps_imu-94hz.bag

# setup and run ROS1 docker container with Kalibr and Allen Variance ROS package
git clone https://github.com/ethz-asl/kalibr.git
cd kalibr/
docker build -t kalibr -f Dockerfile_ros1_20_04 .
FOLDER=/mnt/weightstorage/camera_imu_calibration/
#setup permission for x11 forwarding (if you want, not necessary but helpful)
xhost +local:root
docker run -it -e "DISPLAY" -e "QT_X11_NO_MITSHM=1"     -v "/tmp/.X11-unix:/tmp/.X11-unix:rw"     -v "$FOLDER:/data" kalibr


#Kalibr Docker Container Modification (Since we are Running ROS2 we want to perform Kalibr ROS1 calibrations inside of a container)
# Installed allan_variance_ros package and save a new kalibr based docker image
docker commit <container_id_or_name> whoopnet_cal:latest
todo: add instructions to setup ROS1 Docker container, Kalibr and Allan Variance tools

#[ROS1 System]
#---------------
#first calibrate camera instrinsics (within ros docker container)
rosrun kalibr kalibr_calibrate_cameras --bag calib_cam-30fps_imu-100hz_01.bag --target april_8x8_80x80cm.yaml --models pinhole-equi --topics /drone/camera_raw --bag-freq 10 --show-extraction

# this is same as above but with manual init focal length (clean this up)
KALIBR_MANUAL_FOCAL_LENGTH_INIT=1 data/static_cam/60hz# rosrun kalibr kalibr_calibrate_cameras --bag ../../calib_cam_30fps_imu_94hz.bag --target ../../april_6x6_80x80cm.yaml --models pinhole-equi --topics /drone/camera_raw --bag-freq 10 --show-extraction

#[ROS2 System]
#----------------
#record 12-24hrs isolated static imu data for allan variance calculations
ros2 bag record --output ros2bag_calib_a-variance_12hr_imu-94hz topics /drone/imu
rosbags-convert --src ros2bag_calib_a-variance_12hr_imu-94hz/ --dst ros2bag_calib_a-variance_12hr_imu-94hz.bag

# Inspect rosbag recording
rosbag info ros2bag_calib_a-variance_12hr_imu-94hz.bag 
path:        ros2bag_calib_a-variance_12hr_imu-94hz.bag
version:     2.0
duration:    12hr 17:18s (44238s)
start:       Dec 01 2024 20:42:30.36 (1733085750.36)
end:         Dec 02 2024 08:59:48.75 (1733129988.75)
size:        1.5 GB
messages:    4159230
compression: none [1456/1456 chunks]
types:       sensor_msgs/Imu [6a62c6daae103f4ff57a132d6f95cec2]
topics:      /drone/imu   4159230 msgs    : sensor_msgs/Imu

#Sanity check verified: frequency of imu data 4159230 / 44238 = 94hz

#Create a configuration file
# imu-config-mobula6.yaml 
   imu_topic: "/drone/imu"
   imu_rate: 94
   measure_rate: 94 # Rate to which imu data is subsampled
   sequence_time: 44238 # approx 12 hours in seconds

#[ROS1 System]
#kick off roscore
roscore & 

#calculate allan variance
rosrun allan_variance_ros allan_variance ./ ./imu-config-mobula6.yaml 

rosrun allan_variance_ros analysis.py --data allan_variance.csv --config imu-config-mobula6.yaml 


# finally, calibrate the extrinsics 
Finally calibrate our imu+camera extrinsics
rosrun kalibr kalibr_calibrate_imu_camera --imu-models calibrated --reprojection-sigma 1.0 --target april_6x6_80x80cm.yaml --imu static_imu/imu.yaml --cams static_cam/calib_cam-30fps_imu-100hz_01-camchain.yaml --bag calib_cam_30hz_imu_100hz.bag

Inspect results (time shift reasonable? does the transform matrix make sense? (should represent physical distance between camera and imu sensor)


[ROS2 System]
ros2 launch foxglove_bridge foxglove_bridge_launch.xml
```