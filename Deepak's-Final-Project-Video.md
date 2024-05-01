# Overview
The project proposes to use two web cameras (Logitech C270) on a Raspberry Pi 3 to develop a Stereo Vision system. Both cameras are interfaced with the Raspberry Pi via the USB interface. The RasPi, equipped with an in-tree kernel module for extracting image frames and a userspace application that utilizes a socket to read these frames and perform image processing based on OpenCV libraries, would generate a depth map of the captured 2D image. The project also sends this data to a host PC via a serial interface.

# Video Outline
See [here](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/deka5322_colorado_edu/Ef0mvtm2VABJlJEqTLhmCc8BVRD-wQj8JKklM33Xe96kEw?e=qef00Q)

# The video demonstrates:
- The basic overview of the project
- Work distribution of the individual contributors 
- Challenges faced by each 
- Learnings 
- A demonstration of the project which calculated the depth map of a captured image

# Challenges
My most difficult challenge when implementing this project were:
- Adding python support and associated python support packages in buildroot
- Sending image files via socket to ensure no tearing
- Dual camera set-up

# Lessons learned
- Developed a better understanding of buildroot
- Writing kernel modules for specific applications and use cases
- Image processing concepts and writing userspace applications
- Using sockets to transfer image files
