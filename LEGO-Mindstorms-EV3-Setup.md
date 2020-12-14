In order to control the EV3 motors with EV3 hub, you need to download and use the ev3dev image from here: https://www.ev3dev.org/docs/getting-started/. Insert the MicroSD card into the EV3 hub as shown below.

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3-microsd.jpg" width="60%">	

Then, the Raspberry Pi 4B's USB C port to the USB port on the EV3 hub as shown below.

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3-usb.jpg" width="60%">

Please follow the screencast below to setup the EV3 hub to use with CAIT.

[![EV3 setup](https://img.youtube.com/vi/RaqwDaRCB4A/2.jpg)](https://youtu.be/RaqwDaRCB4A)

In this setup, the Raspberry Pi 4B controls the EV3 hub using a wired USB connection.  The Raspberry Pi 4B's USB C port supplies power to the device.  Because the USB C port is also the only OTG port available, we cannot use it to simultaneously control the EV3 hub and supply power to the Raspberry Pi.  This is why we recommand an external power HAT such as the [PiJuice HAT](https://uk.pi-supply.com/products/pijuice-standard) for this setup.