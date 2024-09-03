### Overview

***
For my final project I will be making a very rudimentary beamforming microphone array. The user will be able to steer the beam using the keyboard. There will be a camera attached the to the system to get a visual representation of what the microphone array is picking up.

The motivation for this came to me when my wife sent me a video she captured on her phone of a bird singing a beautiful song. When I played back the video I heard a lot of ambient noise from the surrounding area and very little of the singing bird. With this device you will be able to capture the nature sounds you really want to listen to.

![Block Diagram](https://github.com/cu-ecen-aeld/final-project-velascorboulder/blob/main/block_diagram.png)
### Target Build System
***
Yocto 5.0 (scarthgap)
### Hardware Platform
***
* Raspberry Pi 4
* [USB Microphone](https://www.amazon.com/DUNGZDUZ-Microphone-Computer-Sensitivity-Mini-Sized/dp/B0CNVZ27YH/ref=sr_1_1?crid=1NXSPIKNXIARG&dib=eyJ2IjoiMSJ9.WorceVNkxO4uy_05A4pxzXIsYkGOw5c2aFBOBhUZ2mdq5yvt07JupfQ30s9-iii3nupJYg_dhNSk8Jzu-1qp2FlaG5kp7Vjruk_uA9ZhoRp9B1edRhw9GnlydEoBhbFn3IHAD1mBop2NCVQn8H_mdTWpCS-Yic_JSX6eZF14Ur50HZ_3YqmrDw2PX_5BRaz2i8B1e64OJqWXTiajFr8oKAXzgJbgIhIw4gRD68VjtDE.QOE9wVdGDA-nXUPP92hlZ6_mk1CLMarl5OAlnkq61vo&dib_tag=se&keywords=dungzduz+usb+microphone&qid=1725254536&sprefix=dungzduz+usb%2Caps%2C143&sr=8-1) : Qty 5
* [Raspberry Pi HQ Camera](https://www.pishop.us/product/raspberry-pi-hq-camera-cs/?src=raspberrypi)
* [TP Link USB Hub](https://www.amazon.com/TP-LINK-UH720-7-Port-Smart-Charging/dp/B00SCX6I8A/ref=sr_1_1?crid=12BBIIJAHOZHE&dib=eyJ2IjoiMSJ9.TfT58x2C_EV7jb1ModsqwCLCYxZokr69a-DhQqNhQwNA9KoloaiprZin0uLggtAirB4eDhFXYLQTq-kqw-NFgPyuE5f7iVajJ8SFL5EMXWylzVRzi76tHrvjqRIk7Oi8UrM1kxxThj7i4ARgKC-62VkGp0RpcxaV6lNjPhvVkhQKOq3CRkNnFpBU_LJDHf2SYO1sGAvwT1qQw7s44BGD6tHTGsCk4T7aOdF82yne-l4._iBDo-ZiZS2-vAGjHC2ipu2dixj6WjjbuKchVv3epE0&dib_tag=se&keywords=tp%2Blink%2Bpowered%2Busb%2Bseven%2Bport%2Bhub&qid=1725254746&sprefix=tp%2Blink%2Bpowered%2Busb%2Bseven%2Bport%2Bhub%2Caps%2C140&sr=8-1&th=1)
### Open Source Projects Used
***
* [gstreamer](https://gstreamer.freedesktop.org/)
* [alsa](https://www.alsa-project.org/wiki/Main_Page)
### Previously Discussed Content
***
I plan to use content from the Yocto course. Specifically the build and runqemu scripts.
I will also be using knowledge from the content that describes how to make daemons and startup scripts so that this application can startup and run automatically on boot up.
### New Content
***
I plan on using gstreamer to combine the audio and video to streams.
I plan on using alsa to collect all the audio streams and mix them together.
### Shared Material
***
No shared material
### Source Code Organization
***
* All code will be hosted on final project repository
* [https://github.com/cu-ecen-aeld/final-project-velascorboulder](https://github.com/cu-ecen-aeld/final-project-velascorboulder)

### Group Overview
***
* Working Independently
### Team Project Members
***
Me
### Schedule Page
***
[Schedule](https://github.com/users/velascorhwee/projects/1/views/1)