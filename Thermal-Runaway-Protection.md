[[Home]] > [[Firmware]] > [[Thermal Runaway Protection]]

Thermal Runaway Protection is an essential safety feature usually provided by your 3D Printer [firmware](https://github.com/3DprinterDiscord/wiki/wiki/Firmware). It will avoid excessive heating which can lead to electrical or thermal fires, and you should test whether it works on your printer before you print for longer times.

## Why do I want thermal runaway protection?

If you like a visual, check out this video of an [aluminum heat block melting](https://www.youtube.com/watch?v=qVjWg2vuWzk). That is what Thermal Runaway is, and what you want to protect again.

Back to words: [FFF](https://github.com/3DprinterDiscord/wiki/wiki/Types-of-Printing#fff) 3d printers work by heating plastics so they turn liquid and can be squirted through a tiny [nozzle](https://github.com/3DprinterDiscord/wiki/wiki/Nozzles). For this to happen, there is a tiny [heater cartridge](https://github.com/3DprinterDiscord/wiki/wiki/Heater-Cartridges) in the [heater block](https://github.com/3DprinterDiscord/wiki/wiki/Heater-Blocks) which draws somewhere between 30 and 80 Watts of power, so the same energy one or two traditional light bulbs would consume. But none of the power is converted into light, it all is converted into heat.
 
The heater cartridge itself does not know what it's purpose is, it's just a resistor that gets warm. The temperature control is done via two other components of a 3d printer: The [thermistor](https://github.com/3DprinterDiscord/wiki/wiki/Temperature-Sensors), and the power regulator feeding power to the heater cartridge.

For the purpose of this description, we won't go into the full detail of how this works, but the simple idea is that the printer firmware knows what temperature you want to reach, reads the output of your thermistor, and if it reads less temperature than wanted, it sends electricity to the heater cartridge. If the desired temperature is reached, power is cut. If you turn off your heater cartridge, the thermistor sees that the temperature decreases continuously.

```  
          HOTEND                                CONTROL BOARD

       ______|______                      |
       ______|______  heatsink            |
       ______|______                      |
            | |  heatbreak                |     power regulator
       .--------------.                   |       .-----.
       |        ( )---+--heater cartridge-+-------|     |-[Firmware]
heater |              |                   |       `-----'   |
block  |         O----+--thermistor-------+-----------------'
       `--------------'                   |
           \___/ nozzle                   |

```
This control loop can fail for three different reasons:

* The thermistor could fail from a torn wire, or have fallen out of it's designated spot (usually a hole in the heater block)
* The heater could fail from a torn wire, or have fallen out of it's designated spot.
* The power regulator fails in a way that it always sends full power to the heater cartridge.

We want to detect these failures because they could lead to the controlling firmware trying to reach the heat desired when either the thermistor or the heater cartridge are not where we expect them to be or aren't working correctly. This is called thermal runaway protection.

The biggest risk is full power to the heater cartridge -- especially the newer 60 to 80W cartridges could melt the heater block (NB RepRapFirmware issues an explicit warning if it determines your heater could reach dangerous temperatures while you tune the heater), and if power is put into a heater cartridge with faulty wires you could easily get an electrical fire. 

The same is true for heated beds to an extent. Even if they are not usually able to reach temperatures beyond 110C, it's still a heating element controlled by an independent thermistor.

In short, we have possible failure modes in 3d printers that can lead to the buildup of excessive heat or electrical shorts, leading to house fires. We want to detect these failures and avoid fires (see X, Y, Z for examples of house fires caused by lack of thermal runaway protection).

## What is Thermal Runaway Protection?

Thermal Runaway Protection is a set of safety precautions in the firmware. It basically covers two cases

* if power is sent to the heater cartridge, but the thermistor does not register a change in temperature within an expected time frame (usually ten to 30 seconds).
* if the thermistor reads a temperature that is far off the expected temperature

Some firmwares also register if the temperature fluctuates wildly or if temperatures do not raise quickly enough even if they do.

When Thermal Runaway Protection was a new feature in Marlin Firmware, it was marked experimental because there was not much experience using it and it was meant for people to test it. Also, every extra feature the firmware has costs memory which is hugely limited on cheap 3d printer controller boards.

As such, many low cost printers do not have Thermal Runaway Protection enabled because the manufacturers either use very old versions of Marlin where it's not the default, or they disable the feature because their cheap controller boards do not have enough memory. Either way, in 2019 manufacturers that do not ship 3d printers with thermal runaway protection enabled act irresponsibly and put aspiring hobbyists houses in danger.

## How do I test whether thermal runaway protection works on my printer?

First of all, ask your printer manufacturer whether they support Thermal Runaway Protection out of the box. Unfortunately, some manufacturers claimed they do in the past but really did not. So for low cost printers in particular, or if you build your own firmware to ensure that this essential safety feature is enabled, you want to test whether it works correctly. Before you take the pains to test yourself, a list of printers that are known to have Thermal Runaway Protection or other safety features such as Min/Max temp disabled is available here, at the Octoprint community. https://community.octoprint.org/t/printers-known-to-ship-with-broken-or-unsafe-firmware/25911

The next step is to check what the firmware believes about Thermal Runaway protection.

For Marlin, the straightforward way is connecting to your 3d printer via USB serial using Pronterface or similar, run the command M115. If the output includes a line that says "Cap:THERMAL_PROTECTION: " followed either by 1 or by 0. If it is 1, the firmware believes Thermal Runaway Protection is enabled, if it is 0, the firmware believes it is disabled. Ideally this guide would end here telling you that if Cap: THERMAL_PROTECTION: 0 is your result, to reach out to your printer manufacturer and ask for an updated firmware with it Thermal Runaway Protection enabled (and you should), but there were cases where the factory firmware returned the wrong value here. So to be sure, you still need to test.

### Test Method 1: Big wrench (thanks to @theholyduck from the 3d printing discord)

Heat the printer up, then take a big wrench or some other big piece of metal and hold it onto the hot-end heater block (remove the silicone sick if your heater block has one). The sudden rapid temp drop should trigger thermal runaway pretty fast.

**CAVEAT: The following instructions ask you to (temporarily) modify the cabling of your 3D Printer. Only do this when you are comfortable doing so. If in doubt, ask a friend to help you or ask online. The minimum things you need to have available to do this and to troubleshoot any issues that may crop up are: Screw drivers, a multimeter, pinout diagram of your 3d printer control board, and a clean desk to work on. We recommend you take photos of everything before you touch any cables for easier reference when unplugging and replugging parts.**


### Test Method 2: Free Floating Cartridge

Another way to test thermal runaway protection is to temporarily remove the heater cartridge from the heater block. For the purpose of testing Thermal Runaway Protection, it does not matter whether the heater cartridge or the thermistor are not in their right spot or disconnected -- the logic reacts to these faults the same way.

Usually the heater cartridge is clamped in the heater block by a grub screw. Loosen the grub screw and gently push the heater cartridge out of the heater block (with an allen key or similar. Be careful not to deform the heater cartridge or block, and take particular care not to move or pull on the delicate thermistor wires).

After that, command your printer to heat the heater block to a normal print temperature (choose Preheat PLA from the LCD controller for example). After a short time (not more than a minute) the printer should issue a safety halt and show THERMAL RUNAWAY PROTECTION.

**CAVEAT: Some Manufacturers break Thermal Runaway Protection!**

For completely unknown reasons, some manufacturers have modified Marlin so that when Thermal Runaway Protection kicks in, the printer is halted, but power to the heater is not cut -- which means the printer is not moving around with a heater element with unknown power state anymore. This is simply unacceptable. To make sure the manufacturer didn't do this completely irrational change, you need to check your heater wires with a volt meter to see whether it still is powered on after Thermal Runaway Protection is triggered. This most likely means you need to open the control box to measure voltage (for example, by using the volt meter tips to touch the screws of the screw-in terminal).

**Don't forget to reinstall the heater cartridge after the test.**

_Optional test: MINTEMP_

Marlin has a feature called MINTEMP where it halts the printer when a minimum temperature has not been reached. Since the thermistor returns -50C on Marlin when disconnected, this will cause an error when the thermistor connection is faulty.

**CAVEAT: This test requires you to open the control box and move cables on your printer. Only change things on the control board when the printer is powered down and unplugged from wall power! Proceed with caution, and if you are in doubt, ask someone with more experience for help.**

### Test Method 3: Disconnect Thermistor

The best way to test this is by disconnecting the thermistor from the control board (it usually is plugged in there, rather than being screwed in like the heater cartridge). Refer to your control boards schematics and don't forget to take reference photos before unplugging the thermistor. This is not the same as Thermal Runaway Protection! But it's also a good feature to have. So if you disconnect the thermistor and your printer issues a MINTEMP error, that is good.

**Don't forget to reconnect the thermistor after the test is completed.**

These two tests will prove whether your printer detects when the thermistor and the heater element's status cannot be matched, and will issue an error, or when the thermistor is not working properly. 

# FAQ

Q: Does this mean I should not buy printers without thermal runaway protection?  
A: You should only buy a printer that does not come with thermal runaway protection if you are willing and able to update the firmware to add this essential set of safety features. But the lack of recent firmware with this feature enabled is a big omission by 3d printer manufacturers.


Q: Where can I get 3d printers that are guaranteed to have thermal runaway protection enabled?  
A: If you go beyond low-budget-printers or buy through specialized resellers, you can ask the manufacturer or reseller about thermal runaway protection. Manufacturers of low-budget printers often give confusing or misleading answers. Buyer beware! In the end, you may need to test yourself (as outlined above)

Q: When I use part cooling, my nozzle temperature drops and Thermal Runaway Protection is triggered. That sucks! Should I disable Thermal Runaway Protection?  
A: No. There are three ways around this:
* Make sure the part cooling fan only directs air directly below the nozzle, and not onto the nozzle or heater block. You may need to add or change your fan duct for that. 
* In Marlin 2.0, enable ADAPTIVE_FAN_SLOWING in Configuration_adv.h, which will slow down your part cooling fan if the temperature drops unexpectedy to avoid accidental trigger of Thermal Runaway Protection from overcooling. To avoid interference with PID tuning the hotend while the fan is running, try enabling NO_FAN_SLOWING_IN_PID_TUNING in Configuration_adv.h as well.
* If you have a high powered cooling setup (like dual 5015 blowers or similar), consider lowering the maximum cooling speed your Slicer sets.

Q: But my friend's brother's niece's uncle said this is all overblown panic! After all, thousands of printers without Thermal Runaway Protection exist and did not burn anyone's house down!  
A: That is not a question, but the answer to that is: Feel free to trust your friend's brother's niece's uncle. We still think it's important to make the decision well-informed.  
