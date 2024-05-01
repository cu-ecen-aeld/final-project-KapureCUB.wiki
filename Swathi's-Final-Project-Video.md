# Overview
The project proposes to use two web cameras (Logitech C270) on a Raspberry Pi 3 to develop a Stereo Vision system. Both cameras are interfaced with the Raspberry Pi via the USB interface. The RasPi, equipped with an in-tree kernel module for extracting image frames and a userspace application that utilizes a socket to read these frames and perform image processing based on OpenCV libraries, would generate a depth map of the captured 2D image. The project also sends this data to a host PC via a serial interface.

# Video Outline
See [here](https://drive.google.com/file/d/1drdmkikXmjmPE7bSlXGSCVKrKMp0tzpg/view?usp=sharing)

# The video demonstrates:
- The basic overview of the project
- Work distribution of the individual contributors
- Challenges faced by each
- Learnings
- A demonstration of the project which calculated the depth map of a captured image

# Challenges
My most difficult challenge when implementing this project were:
- Driver loading on Buildroot issues
- Wifi Configuration
- SSH into RPi
- Testing Driver on Buildroot without socket application

# Lessons learned
- Developed a better understanding of buildroot
- Writing kernel modules for specific applications and use cases
- Image processing concepts and writing userspace applications
- Using sockets to transfer image files
