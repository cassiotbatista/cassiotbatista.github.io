---
title: "Headless NVIDIA Jetson Orin Nano setup via UART using a Raspberry Pi"
summary: "Repurposing an existing embedded Linux device as a hardware debugging interface"
date: 2026-12-12
draft: false
cover:
  image: IMG_9971.JPG
  relative: true
---

Following [NVIDIA's official quick start guide](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/quick_start.html),
the first step requires the user to check the UEFI firmware version before
installing the OS. What happens then if the user is unable to output 
video to a monitor?

In that case, the guide refers to a "headless serial" option, instructing the 
user to connect a USB-to-TTL adapter to the Button Header of the Jetson Orin 
Nano, which in turn allows the board's config window to be transferred via 
UART to the terminal of another machine (a laptop, let's say.)
But again, what happens then if the user doesn't have such cable?

Here's where the things get interesting --- and possibly over-complicated,
which justifies them being fun. 
In my case, I didn't have an external display nor a TTL adapter, but I 
happened to have a Raspberry Pi 4B and a couple of jumper wires, which allowed 
me to use it as the bridge between my laptop and the Jetson Orin Nano in the
following fashion:


```mermaid
graph LR; 

a[Laptop] <-. SSH .-> b[Raspberry\nPi 4B];
b <-. UART .-> c[Jetson\nOrin Nano];
```

![](mermaid-overview.png)

In other words:

- My laptop was acting as the external display and keyboard, instead of
  connecting physical devices to the Jetson board via DisplayPort or USB ports;
- My Raspberry Pi (with jumper wires) was acting as the USB-to-TTL cable.


## Motivation: Checking Jetson's BIOS

I went through all that hassle first to confirm the following:
Jetson's UEFI firmware version, which is 
shown close to the header in the BIOS setup screen (`36.4.7-gcid-*`.)
The procedure, however, also allowed me to install the OS all the way to 
network config prior to my first successfull SSH connection directly to the 
Jetson.

Remember that at this point the Jetson has just been unboxed, so no OS or 
network connection are available so far. Nor are the storage devices yet 
connected, so no SD cards and no SSDs as well.

![](IMG_9970.JPG)


## Disclaimers 

:information_source:
Flashing NVIDIA's official iso image into a flash drive with BalenaEtcher or
other tool is also covered in the official getting started guide and therefore
beyond the scope of this blog post, which should be read as an addition to
NVIDIA's official guide instead of a replacement to it.

:information_source:
Raspberry Pi OS and network config are beyond the scope of this blog post, as
it'll focus mostly on things required to get the UART connection working.

:warning:
This comprises the Button Header of the Jetson Orin Nano (J14), which is NOT 
the 40-pin expansion header (J12) you see exposed at the edge of the board!
The J14 is rather placed underneath the fan!
I almost made the mistake of plugging the wires on the wrong pinheads :)

:warning: 
It's safer to plug the wires when both boards are still powered off.

:warning: 
This is NOT amongst the easiest ways of setting up the Jetson Orin Nano, but it
works for someone like me who:

- Did not have an external display with a DisplayPort port
- Did not have an external USB keyboard 
- Did not have a USB-to-TTL adapter cable
- Happened to have a Rasperry Pi
- Happened to have three jumper wires
- Wanted to have some fun


## Raspberry Pi UART Bridge: How To

| Raspberry Pi Pinout | Jetson J14 Button Header Pinout |
|--|--|
|![](rpi-pinout.png)|![](jetson-button-header-pinout.png)|

Following the pinout found in the respective official docs of both boards
(check the referneces section at the end of the post), the connection of the 
jumper wires would look like this. Raspberry Pi pins are the ones on the left.
The description of each pin is highlighted in blue and red for the
Raspberry Pi and Jetson Orin Nano boards, respectively, in the screenshots
above. For the color of the jump wires, check the thumbnail picture at the
beginning of the post.

```mermaid
graph LR;

r_gnd((GND\nPin 6)) <-. black jumper .-> j_gnd((GND\nPin 7));
r_tx((TX\nPin 8))   <-. white jumper .-> j_rx((RX\nPin 3));
r_rx((RX\nPin 10))  <-. grey  jumper .-> j_tx((TX\nPin 4));
```

![](mermaid-pin-conn-layout.png)

Power on the Raspberry Pi first, connect to it through SSH and install 
[`picocom`](https://man.archlinux.org/man/extra/picocom/picocom.1.en),
which will allow us to read serial data from the TX and RX pins. Then power on
the Jetson and execute the following on the Raspberry Pi:

```bash
sudo picocom -b 115200 --flow n /dev/serial0
```

If everything goes right, you may be able to see some boot messages now. Press
`ESC` as if there was no tomorrow until the boot menu shows up and *voilà*! You
should now be able to see the BIOS setup screen with the UEFI firmware version 
on it.

Now you have a decision to make, depending on which version is your firmware.
[NVIDIA's official quick start guide](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/quick_start.html) states that if your firmware is older than 36.0, you gotta 
update the JetPack 6.x path before installing the OS. In my case, since I got
version 36.4, I could go directly to installing the OS.

For installing the OS, I went through the following steps (in order):

- Power off both boards (in Jetson's case, just unplugging it for the power
  outlet, since the options in the boot menu are limited.)
- Plug SSD under the Jetson board (one can also install the OS on an SD card)
- Stick the flash drive with the imaged already "burned" into it in one of the
  Jetson's USB ports
- Power on the Raspberry Pi, connect to it through SSH and get ready to call 
  `picocom` once again
- Power on the Jetson
- Execute the same `picocom` command as above in the Raspberry Pi and keep
  pressing `ESC` as if your life depended on it

Now instead of just checking how beautiful the boot menu is, our task is to
change the boot type to "USB" in order to make the firmware read it from our 
USB sticker. 

Save everything and wait for reboot. Section 5.1 of
[NVIDIA's official quick start guide](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/quick_start.html) states that you, a human being, should stay in the loop in 
order to press `Y` when prompted to updated the firmware, as per the picture 
below. Pay attention not to  miss this step, which in my case updated the UEFI 
firmware from 36.4 to 39.2!

![](IMG_9975.JPG)

After that, everything went on smoothly. It takes a couple of minutes, then
another prompt asks if you want to "*Install the Jetson ISO*", an option you 
should select for it to install the OS on your SSD NVME. Then the
[OOBE wizard](https://docs.nvidia.com/jetson/archives/r39.2.2/DeveloperGuide/SD/FlashingSupport/OOBE.html)
will let you fill in your data (username, password, etc.) and local network 
info in a very Ubuntu-like way, but in the terminal rather than on GNOME.

As soon as your Jetson is connected to the local network via Wi-Fi, you 
should be able to access it via SSH the same way you access your Raspberry Pi.

Hope this helps! Feel free to write in case of any questions :)


## References: 

- https://www.raspberrypi.com/documentation/computers/raspberry-pi.html
- https://developer.nvidia.com/embedded/downloads (search for the doc
  "*Jetson Orin Nano Developer Kit Carrier Board Specification*")
