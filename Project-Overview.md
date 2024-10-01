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
* [NexiGo USB Webcam](https://www.amazon.com/NexiGo-N930P-Gen-Autofocus-Microphone/dp/B088TSR6YJ/ref=sr_1_1_sspa?dib=eyJ2IjoiMSJ9.i1V_0iSo0RWHkyUmMdlT_8IA2FEXd5p1i_TJUPKN-jfCtjBn4JcuPtJdOCqKGvBQ1ARW5pkoD58cobyJScUr77687XmNSQqoyjQZM6HC5JSti1mSUJ2bGGn4N5AtFpjbBDEClUymuqIju-UO6bg3dGbeB55wxbE4p5CDw-m7natamex94YVo_RD1P98p3_8vIFLztriMx3qv4N9nZpZJSLNmGfVb9yXTXk4chKVYKQo.3Pw4Y-AjWSpPaKYIGLvhHeM5IUdUaKZ9bseXcXnHnO0&dib_tag=se&hvadid=698497047736&hvdev=c&hvlocphy=9210388&hvnetw=g&hvqmt=e&hvrand=15673875962310790084&hvtargid=kwd-2301160906443&hydadcr=954_1014973519&keywords=nexigo%2Bn60%2B1080p%2Bwebcam%2Bwith&qid=1727763927&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1)
* [TP Link USB Hub](https://www.amazon.com/TP-LINK-UH720-7-Port-Smart-Charging/dp/B00SCX6I8A/ref=sr_1_1?crid=12BBIIJAHOZHE&dib=eyJ2IjoiMSJ9.TfT58x2C_EV7jb1ModsqwCLCYxZokr69a-DhQqNhQwNA9KoloaiprZin0uLggtAirB4eDhFXYLQTq-kqw-NFgPyuE5f7iVajJ8SFL5EMXWylzVRzi76tHrvjqRIk7Oi8UrM1kxxThj7i4ARgKC-62VkGp0RpcxaV6lNjPhvVkhQKOq3CRkNnFpBU_LJDHf2SYO1sGAvwT1qQw7s44BGD6tHTGsCk4T7aOdF82yne-l4._iBDo-ZiZS2-vAGjHC2ipu2dixj6WjjbuKchVv3epE0&dib_tag=se&keywords=tp%2Blink%2Bpowered%2Busb%2Bseven%2Bport%2Bhub&qid=1725254746&sprefix=tp%2Blink%2Bpowered%2Busb%2Bseven%2Bport%2Bhub%2Caps%2C140&sr=8-1&th=1)
### Open Source Projects Used
***
* [gstreamer](https://gstreamer.freedesktop.org/)
* [alsa](https://www.alsa-project.org/wiki/Main_Page)
* [v4l2](https://www.kernel.org/doc/html/v4.9/media/uapi/v4l/v4l2.html)
### Previously Discussed Content
***
I plan to use content from the Yocto course. Specifically the build and runqemu scripts.
I will also be using knowledge from the content that describes how to make daemons and startup scripts so that this application can startup and run automatically on boot up. I will also use material covered about threads to be able to record seven microphones at the same time.
### New Content
***
I plan on using gstreamer and to combine the audio and video to streams.
I plan on using alsa to collect all the audio streams and mix them together.
I plan on using v4l2 to control and record video.
### Shared Material
***
No shared material
### Source Code Organization
***
* Yocto project setup will be stored here:
* [https://github.com/cu-ecen-aeld/final-project-velascorboulder](https://github.com/cu-ecen-aeld/final-project-velascorboulder)
* Main Application will be stored here:
* [https://github.com/velascorhwee/final-project-assignment-micarray](https://github.com/velascorhwee/final-project-assignment-micarray)

### Group Overview
***
* Working Independently
### Team Project Members
***
Me
### Schedule Page
***
[Schedule](https://github.com/users/velascorhwee/projects/1/views/1)