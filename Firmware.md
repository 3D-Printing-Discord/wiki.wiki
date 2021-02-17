[[Home]] > [[Firmware]]

Firmware is software which governs the behaviour of hardware devices. In contrast with drivers, firmware is used on the device itself and is part of the device, whereas drivers talk to the device to get it to do stuff. In 3D printers, the firmware often is also capable of running a print program by itself by executing a [G-code](https://github.com/3DprinterDiscord/wiki/wiki/G-Code) file.

This page is incomplete. You can help by expanding upon it. For more details on how to contribute to this wiki see the [how to contribute](https://github.com/3DprinterDiscord/wiki/wiki/How-to-contribute-to-this-wiki) page.|
:--:|

### List Of Major Firmware Releases

* [Marlin](https://marlinfw.org)
A firmware which started out on 8-bit devices like the Arduino/RAMPS combination. It is characterised by its flexibility. The v1 releases support many 8-bit RAMPS clones and boards which evolved from that type of setup. The v2 releases offer an even more flexible firmware setup which can handle many types of CPUs, including 32-bit CPUs, a wide variety of stepper drivers and many sensing options. It runs both program control and hardware control on the same CPU. It only offers basic interface through a screen on the device combined with input buttons and/or rotary encoder or remote control via USB.
  * [Video Explanation of Marlin](https://youtu.be/U8_ldMckGDE)
  * [Marlin discord server](https://discord.gg/qudwZS6)
  * [Marlin G-Code Index](http://marlinfw.org/meta/gcode/)

* [RepRap Firmware](https://reprap.org/wiki/RepRap_Firmware)
A firmware for 32-bit boards like the Duet series boards. Runs both program control and hardware control on the same CPU. Offers rich web interface with extensive management options in the web interface, but also allows for control via a screen and input buttons and/or rotary encoder or remote control via USB.

* [Klipper](https://github.com/KevinOConnor/klipper)
A firmware which aims to adhere to a more strict control scheme where program control and device control is separated into two different control loops. You'll need a Raspberry Pi to control subcontrollers. Subcontrollers can be a wide variety of 8- and 32-bit boards. Klipper can achieve amazing speed due to the decoupling of hardware control and program execution without the need for advanced 32 bit controllers for the hardware control loop. Can be controlled through a web interface.