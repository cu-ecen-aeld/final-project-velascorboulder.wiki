### Overview
***
I will give a demonstration of my rudimentary microphone array beamformer with video. The user applies power to the raspberry pi and the application starts up after initial boot of the Raspberry Pi. The user can then increase gain by pressing the 'w' key on the attached keyboard. Decrease gain by pressing the 's' key. The user can also change the direction of arrival of the source signal using the 'a' and 'd' key. Here is a visual explanation of the simple delay sum beamformer:
![delaysum](https://github.com/user-attachments/assets/89a27c63-4a78-41fd-91cc-f2a05768137c)
You can use simple trigonometric equations to calculate the delay needed for each microphone. I provided a link where there's further explanations.
Useful Site for more information:
https://thesofproject.github.io/latest/algos/tdfb/time_domain_fixed_beamformer.html

### Video Outline
***
* Walkthrough hardware setup
* Turn on Raspberry Pi
* Show application startup 
* Show controls, gain+, gain-, DoA

[Demo Video](https://drive.google.com/file/d/1-3quAz0icKh9B8o1tC3bvCVFq_MojAAc/view?usp=drive_link)
### Challenges
***
* Getting order of microphones correct. In order for algorithm to work, you have to delay the microphone signal of specific microphones a certain amount of samples. For example, if I want to delay microphone #3 by 3 samples, the application has to know which mic is #3 and so on. I had to use libusb to gather information about the devices and correlate usb port number with index in the microphone array.
* Getting mipi camera working was a challenge. I had a Raspberry Pi HQ camera that I wanted to use, but I could not get that working with a custom yocto build. I tried and searched online for a long time but couldn't find the root cause of the problem. I resorted to using a USB camera, which I got working without any problems. 
* The Raspberry Pi has severe limitations on it's USB bandwidth. When I wrote and debugged the application on my host machine it worked flawlessly with seven microphones. But when I compiled and ran the Raspberry Pi, it could only handle five microphones at a time. So I switched to using only five microphones. Then, when I integrated the USB camera, it could only handle 3 mics and the camera. So the final project uses 3 microphones and one usb camera.
* Trying to find and install all the right packages for my custom yocto build was challenging. Aside from all the gstreamer installs, I had to use a bbappend file to include the kmssink on gstreamer.
* Something useful that I ended up doing was installing all the dev packages so that I could debug the application on the actual Raspberry Pi hardware. That made completing the application much faster.
* The latency between all the USB devices is excessive and not that predictable, so there is a lot of lag and it's hard to tell that the microphone array beamformer is even doing anything.
### Lessons Learned
***
The most important topics that I learned from this project were:
* Yocto. I definitely got more familiar and more comfortable with setting up projects with yocto. It feels like I just scratched the surface though.
* Working with audio and video takes up a lot of data bandwidth. Using USB for all devices will be very limiting. Probably not the best choice for multi device applications.
* Gained experience working the the alsa, v4l2, and gstreamer libraries to work with audio and video.