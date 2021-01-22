
## 1.1 LEGO Mindstorms EV3 Setup

To control the EV3 motors with the EV3 hub, you will need to download and use the ev3dev image from here: https://www.ev3dev.org/docs/getting-started/. Insert the MicroSD card into the EV3 hub, as shown below.

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3-microsd.jpg" width="60%">	

Once the EV3 hub is up and running, select **Wireless and Networks** from the menu.  

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3dev-1.png" width="30%">

Then select **Bluetooth**. 

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3dev-2.png" width="30%">

In the **Bluetooth** menu, make sure the **Powered** option is checked. 

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3dev-3.png" width="30%">

Then select **Start Scan**.

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3dev-4.png" width="30%">

Scroll down to the device list below. Select your Raspberry Pi's hostname when it appears on this list.  For example, My Raspberry Pi's hostname is **caitv1**, so I will select **caitv1** from this list. 

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3dev-5.png" width="30%">

Then select **pair** from the pop-up menu and click **accept**.

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3dev-6.png" width="30%">

Once paired, the device menu will have a set of new options. Select **Network Connection**.

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3dev-7.png" width="30%">

In the **Network Connection** menu, select **Connect**.

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3dev-8.png" width="30%">

Once connected, you should see a screen like the one below.

<img src="https://github.com/cortictechnology/cait/blob/main/images/ev3dev-9.png" width="30%">

Next, on your RPi, please follow the screencast below to setup the RPyC service on EV3 hub.

<a href="https://youtu.be/RaqwDaRCB4A"><img src="https://github.com/cortictechnology/cait/blob/main/images/ev3_screenshot.png" width="65%">

In this setup, the Raspberry Pi 4B controls the EV3 hub using a Bluetooth connection. After the hub is connected to the RPi, you will be able to initialize the EV3 hub in CAIT's visual programming interface. You are now ready to write programs to control the EV3 motors attached to the hub. We recommend an external power HAT such as the [PiJuice HAT](https://uk.pi-supply.com/products/pijuice-standard) for better portability.  Alternatively, you may connect an off-the-shelf battery bank to the Raspberry Pi's USB-C port to provide power.

## 1.2 LEGO Mindstorms Robot Inventor Kit Setup

Before proceeding, make sure you have first set up the Robot Inventor/Spike Prime Hub by following the instructions from the LEGO Inventor mobile app. 

<img src="https://github.com/cortictechnology/cait/blob/main/images/IMG_3867.PNG" width="30%">	

Most importantly, make sure you updated the hub's firmware and motors to the latest version using the official LEGO Mindstorms App. 

Once the hub is updated correctly, you can connect the hub to a Raspberry Pi 4B using Bluetooth. Press the Bluetooth button on the Robot Inventor Hub. You will see this hub with its MAC address in CAIT's Visual Programming Interface. Once the hub is added into the **Initialize Control** block, CAIT will take care of the connection and control.  Like in the EV3 setup, you can use either a Raspberry Pi Power HAT or a battery bank for power.

<img src="https://github.com/cortictechnology/cait/blob/main/images/robot_inventor_scan.png" width="50%">