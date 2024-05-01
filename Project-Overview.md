# Overview
The project proposes to use two web cameras (Logitech C270) on a Raspberry Pi 3 to develop a Stereo Vision system. Both cameras are interfaced with the Raspberry Pi via the USB interface. The RasPi, equipped with an in-tree kernel module for extracting image frames and a userspace application that utilizes a socket to read these frames and perform image processing based on OpenCV libraries, would generate a depth map of the captured 2D image. The project also sends this data to a host PC via a serial interface.

The cameras, being slightly skewed, capture the object in the FOV from two different angles. This difference in observation, considering the focal lengths along with the technique of triangulation, would estimate the depth in 3D of the 2D images captured. The image frames are sent to the Raspberry Pi over the USB interface, where our written kernel module would read them and send those to a user-space image processing application via a socket. The depth estimation would be done here, and the generated result is sent to the host PC via a serial line.

The project aims to utilize the simple web camera systems available in our daily lives and use them to create a 3D depiction of the world they see.

# Goals
- Build custom Linux distribution images for the target Raspberry Pi devices using Buildroot.
- Implement a kernel driver for Logitech C270 USB camera and successfully extract image streams.
- Implement image streaming between the module and the user application using socket programming.
- Develop a stereo vision algorithm that utilizes this data and provides a sort of depth map of the captured image.

# Motivation
The project aims to leverage the ubiquity of everyday web cameras to create a 3D representation of the world they observe. By employing readily available hardware like Raspberry Pi and web cameras, we employ and leverage the learnings we have acquired during the AESD course to provide a simple but robust, plug-and-playable solution.

# Block Diagram
![Figure 1: Block Diagram for Stereo VisionPi system.](https://github.com/cu-ecen-aeld/final-project-KapureCUB/blob/master/block-diagram.jpg) Figure 1: Block Diagram for Stereo VisionPi system
![Figure 2: Layer diagram of the software stack](https://github.com/cu-ecen-aeld/final-project-KapureCUB/blob/master/Layer-diagram.png) Figure 2: Layer diagram of the software stack

# Target Build System
The target build system would be Buildroot.

# Hardware Platform
One Raspberry Pi 3 board would be utilized. We will procure the board from the department. Following additional hardware would be used:

- [2 Logitech C270 Cameras](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html)
- SD cards for booting kernel and filesystem
- Associated cabling

# Open Source Projects Used
- [OpenCV](https://opencv.org/releases/)
- [Raspberry Pi Build reference](https://www.stefanocottafavi.com/raspberry_buildroot_xcompile/) 
- [Stereo Vision project reference](https://github.com/savnani5/Depth-Estimation-using-Stereovision)

# Previously Discussed Content
- Socket Programming from assignment 6 
- Custom Linux Image build using Buildroot

# New Content
- Deploying actual Linux image into Raspberry Pi
- Interfacing USB camera by implementing an in-tree module in the kernel space
- Implementing Stereo vision algorithm using OpenCV
- Future implementation towards a real-time depth heat map of the video stream

# Shared Material
- https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/OpenCV-3-Setup-in-Buildroot 
- https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support

# Source Code Organization
- Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-SwathiVenkatachalam.git 
- Camera Driver Code will be hosted at https://github.com/SwathiVenkatachalam/AESD_Camera_Driver
- Application code will be hosted in a repository at https://github.com/cu-ecen-aeld/final-project-KapureCUB.git
- Extra Credit Wiki Page is at https://github.com/cu-ecen-aeld/final-project-SwathiVenkatachalam/wiki/Stereo-Vision-System

# Group Overview
Team project members: 
- Swathi Venkatachalam (swve3352@colorado.edu) 
    * Buildroot Setup on Raspberry Pi
    * Camera Driver

- Deepak Kapure (deka5322@colorado.edu)
    * OpenCV Stereo Vision Application
    * Socket Server Implementation

# Schedule Page
The project schedule can be found [here](https://github.com/users/KapureCUB/projects/1/views/1).

# Student Video Demos
[Deepak's project video demo](https://github.com/cu-ecen-aeld/final-project-KapureCUB/wiki/Deepak's-Final-Project-Video)

[Swathi's project video demo](https://github.com/cu-ecen-aeld/final-project-KapureCUB/wiki/Swathi's-Final-Project-Video)