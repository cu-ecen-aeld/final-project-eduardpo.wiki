# Overview
Final project will implement: **Doorbell security camera**.
<br />Resulting product will support Infra red movement detection with video cupturing.
<br />Based on upcoming research it might also have support for Face recogniiton (tentatively).
<br />It can also be used as a home security camera that will send alerts.

## Components:
1. raspberrypi 4b
2. Pasive Infrared sensor (PIR).
3. Raspberry PI Camera Module V2.
4. Raspberry Pi 4 Case Fan.
5. Case for PIR sensor and raspberry PI Cameras.

![](https://www.geeky-gadgets.com/wp-content/uploads/2022/08/project-layout.webp)
![](https://content.instructables.com/F5P/CNU6/JGGTUTLE/F5PCNU6JGGTUTLE.jpg?auto=webp&frame=1&width=1024&height=1024&fit=bounds&md=MjAxOC0wNC0yOSAxMTo1MDowNi4w)
![](https://core-electronics.com.au/media/catalog/product/cache/d5cf359726a1656c2b36f3682d3bbc67/p/i/pir-camera-case-for-raspberry-pi-4-the-pi-hut-tph-062-40060389884099_700x.jpg)


# Target Build System
The Yocto Project: https://www.yoctoproject.org/

# Hardware Platform
## raspberry pi 4b:
https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki
<br /><br />I'm gonna use a **BSP meta-raspberrypi layer** for building the target system image:
<br />https://docs.yoctoproject.org/bsp-guide/bsp.html#bsp-layers

Here is the checklist of the hardware I plan to purchase:
1. https://www.raspberrypi.com/products/raspberry-pi-4-model-b/
2. https://www.raspberrypi.com/products/camera-module-v2/
3. https://www.raspberrypi.com/products/raspberry-pi-4-case-fan/
4. https://randomnerdtutorials.com/raspberry-pi-detect-motion-pir-python/
5. https://core-electronics.com.au/pir-camera-case-for-raspberry-pi-4-3.html

# Open Source Projects Used
<br />https://www.yoctoproject.org/
<br />https://randomnerdtutorials.com/raspberry-pi-motion-detector-photo-capture/

# Previously Discussed Content
Yocto project and build systems 

# New Content
MQTT

# Shared Material
N/A

# Source Code Organization
Yocto Layer Repository will be hosted at:
<br /><br />https://github.com/cu-ecen-aeld/final-project-eduardpo
<br /><br />Motion alert logic at:
<br /><br />https://github.com/eduardpo/motion-stream

## Team project members:
Eduard Polyakov (eduardpo)

# Schedule Page
Final Project Schedule Page: 
<br /><br />[schedule_page_link](https://github.com/users/eduardpo/projects/5/views/1)