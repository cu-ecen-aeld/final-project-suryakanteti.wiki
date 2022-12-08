# Overview
This page provides an overview of Surya's contribution to the AESD Final Project.

# Video Outline

**Project Video GitHub Link:** https://user-images.githubusercontent.com/81984166/206369849-5dd38c8f-feea-4bd2-a5be-14873822bc44.mp4

**Project Video Google Drive link:** https://drive.google.com/file/d/1avXqnhETGP2ShB7VzU0NzOnflrXdIJZc/view?usp=sharing

The video demonstrates:
* Project Overview
* Buildroot setup and deploy
* GPS application code (GPS message format, code structure and interfaces)
* Sensor data integration with socket

# Challenges
My most difficult challenges when implementing this project were:

1 **Working with buildroot**

Associated Task: [Buildroot image deployment check](https://github.com/cu-ecen-aeld/final-project-PeterBraganza/issues/9) 

* We had issues with setting up the buildroot and flashing an image onto the beaglebone black board. Somehow the image built using the latest buildroot version would boot up only a few times and fail the other times. 
* This issue did take a while to debug, because though the configuration looked the same, but the image was failing to boot at times. So, I changed the buildroot version to "2019.05" , since it is known to be working with the patches as well.  Eventually, I didn't continue trying to debug the issue, owing to the time constraints.

2 **Integrating the sensors' data with the socket**

Associated Task: [UART and I2C code Integration with socket](https://github.com/cu-ecen-aeld/final-project-PeterBraganza/issues/12)

* During the integration of GPS and accelerometer code with socket, the values displayed on the client weren't exactly as they were supposed to be. It was challenging to debug the issue with the socket communication and parsing through printf / syslog and having to build an image everytime to test it. 

# Lessons Learned
My key learning from this project would be:

1 **Understand dependent code thoroughly**

* Initially, my GPS application layer code used the lseek() function (since I used a text file to test the logic) by reading multiple bytes at once from the driver, which made it a little complex. 

* Turns out the driver we used doesn't allow lseek() (which seems to be the case for most of the device drivers) and only returns one byte at a time. I had to change my application code accordingly to work with the driver.

Also, to debug in a known to be working setup to narrow down the issue.

My technical learnings from this project would be:

* Git
* Buildroot
* Application layer code and debugging (parsing etc.)
* Socket communication and little bit of networking concepts