This page is incomplete. You can help by expanding upon it.|
:--:|
If you've not contributed to this wiki before, some guidance and help can be found on this page: [How to contribute to this wiki](http://www.reddit.com/r/3DPrinting/wiki/HowToContribute).|

*****


##WHAT IS G-CODE?

G-code is a file type that tells a printer what to do. Slicing software takes 3D files and turns it into G-code. If your printer uses something proprietary instead of G-code, then it's much harder to troubleshoot and modify. You can't benefit from future improvements to the software, unless the specific company you're backing supports it. For example, this is on kickstarter right now. It's not exactly useful, but it's something new. For a more useful example, take a look at BotQueue, which lets you manage a bunch of 3D printers of the web. There's also no gurantee your 3D printer will work with different types of filament or nozzle diameters unless it uses G-code, and you won't be able to use things like the Universal Paste Extruder (a 3D printable extruder that uses icing) or upgrade your print to use multiple extruders.

Marlin keeps a great index of the gcode their firmware takes [here](http://marlinfw.org/meta/gcode/).

##WHAT IS FIRMWARE?

Firmware is software which governs the behaviour of hardware devices. In contrast with drivers, firmware is used on the device itself and is part of the device, whereas drivers talk to the device to get it to do stuff. In 3D printers, the firmware often is also capable of running a print program by itself by executing a G-code file.

###LIST OF MAJOR FIRMWARE RELEASES

* [Marlin](https://marlinfw.org)
A firmware which started out on 8-bit devices like the Arduino/RAMPS combination. It is characterised by its flexibility. The v1 releases support many 8-bit RAMPS clones and boards which evolved from that type of setup. The v2 releases offer an even more flexible firmware setup which can handle many types of CPUs, including 32-bit CPUs, a wide variety of stepper drivers and many sensing options. It runs both program control and hardware control on the same CPU. It only offers basic interface through a screen on the device combined with input buttons and/or rotary encoder or remote control via USB. A great explaination of marlin can be found in [this video](https://youtu.be/U8_ldMckGDE). They also have a [discord server](https://discord.gg/qudwZS6)

* [RepRap Firmware](https://reprap.org/wiki/RepRap_Firmware)
A firmware for 32-bit boards like the Duet series boards. Runs both program control and hardware control on the same CPU. Offers rich web interface with extensive management options in the web interface, but also allows for control via a screen and input buttons and/or rotary encoder or remote control via USB.

* [Klipper](https://github.com/KevinOConnor/klipper)
A firmware which aims to adhere to a more strict control scheme where program control and device control is separated into two different control loops. You'll need a Raspberry Pi to control subcontrollers. Subcontrollers can be a wide variety of 8- and 32-bit boards. Klipper can achieve amazing speed due to the decoupling of hardware control and program execution without the need for advanced 32 bit controllers for the hardware control loop. Can be controlled through a web interface.