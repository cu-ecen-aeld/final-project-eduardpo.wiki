# Overview

This page provide's an overview of <Eduard's> contribution to the AESD Final Project <Projectname>

# Video Outline
# See the video:  
https://drive.google.com/file/d/1V7DNqjobaTIAzQya0IdUDQUwB6ACIetO/view?usp=sharing

The video demonstrates:
* Security camera setup that integrates a Raspberry Pi and a PC which serves as the monitoring station.
* The Raspberry Pi is connected to an official Raspberry Pi Camera and a PIR (Passive Infrared) sensor.
* The Raspberry Pi along with Camera and PIR sensor are housed in a customized RPI case with an added fan for cooling.
* MQTT is the communication protocol used between the Raspberry Pi and the monitoring station.
* There are two main pices of SW: 
  first is the movement detection service running on Raspberry Pi, with Linux built by means of Yocto project,
  second is a listening service subscribed to MQTT alerts which is running on PC with another Linux OS on it.
* Once the motion is detected by the PIR sensor, the movement detection service on Raspberry Pi sends an MQTT alert towards monitoring 
  station along with video stream.
* Every time MQTT alert is received by monitoring station, the listening service plays the video stream for 30 seconds period.

## Challenges
My most difficult challenge when implementing this project were:
* Mounting the fan inside RPI case in the very limited space, my previouse Pi burnt out of overheating issue
* Integrating the IMX219 Camera Module with a Linux System (Yocto Build)
* Gstreamer, libcamera integration, was not an easy task in terms of linux/yocto packages compatibility
* rpicam-apps usage

## Lessons Learned
The most important topics I learned from this project were:
* How to emulate Raspberry Pi with Qemu/Yocto build
* How to integrate and use Raspberry Pi multimedia, and solve linux/yocto packages compatibility issues
* The mistery of how the video pipeline works


