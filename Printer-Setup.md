[[Home]] > [[Guides]] > [[Printer Setup]]

Setting up your printer correctly is essential in achieving high quality and dimensionally accurate prints! This page goes through some common issues you will encounter when first setting up an [FFF](https://github.com/3DprinterDiscord/wiki/wiki/Types-of-Printing#fff) 3D printer.

This page is incomplete. You can help by expanding upon it. For more details on how to contribute to this wiki see the [how to contribute](https://github.com/3DprinterDiscord/wiki/wiki/How-to-contribute-to-this-wiki) page.|
:--:|

## Bed Springs

A common issue encountered after the initial setup of the printer is the distance between the nozzle and bed drifting. This is usually attributed to the bed springs being weak and most people immediately recommend replacement with a stiffer spring. While this will sometimes fix the problem, there is no need to run out and replace the springs. 

Proper installation of the springs requires you to crank them down until they are completely tight and then back them off 1 full turn ONLY. You want to then bring your Z-Stop down to meet the bed at its highest point. 

The safest way to accomplish the placement of the Z-Stop (for microswitches) is to leave the printer powered off and gently lower the Z axis by rotating the Z rod until it just touches the bed. Then raise the Z-Stop until the arm is fully depressed. This will leave the gap a little larger than desired, but as you get better with the machine, you can fine tune this process (there is an audible click when the switch is triggered) but ensure you have a small spacer under the nozzle. 

The springs are now tight, and you won’t have to worry about the drift anymore. Time to begin tramming the bed. 

## Tramming the Bed (Leveling)

The reason you will see the repeated use of the word “tramming” through this guide is to instill the idea of accuracy and repeatability. The goal of this process is to ensure that the nozzle is a consistent distance from the bed along both the X and Y axis. When combined with the reasonable fixed height of the bed (because of spring stiffness), you will find that this is a calibration step that is rarely done. Also note… The distance selected when tramming is irrelevant. If you have a 10mm gauge block, or a .1mm feeler gauge, they will both work fine. 

Often, copier paper is suggested for the tramming process. It can be used, but unless you are sure of the thickness, it is better to use a feeler gauge. If paper is all you have, and you don’t have a set of calipers please use the default .1mm used below. 

In addition to providing the tool path that the nozzle will follow, the slicer also calculates the volume of plastic that should be extruded to provide a specific width for each line. It does this by pushing the filament through the hotend and depositing by volume. If the height of the Z axis is too high, there will not be enough plastic extruded to provide the proper line width. You will be able to see this pretty easily as each path does not touch the one next to it. This is often described as a stringy first layer. If the Z axis is too low, there will be too much plastic extruded and you will see this as a bubbling on the top and bottom layers. Calibration of the extruder will also be required to ensure the line width is accurate. This section will only cover the Z height. 

The process begins deciding what tool you will use to tram the bed with. For those of you with paper, stick to .1mm! Once the tool is selected, you will want to measure its thickness and write it down. You will substitute that value for the .1mm used in the remainder of this section. Power on the printer and follow the steps below. 

1. Auto Home the printer. This should move the nozzle to the X, Y, and Z stops. 
2.	Go through the printer menu and find the option to move the Z Axis. You will want to move the Z axis to + .1mm (or the thickness of your gauge). Note that you may use the Z-Offset function if your printer will allow you to go below .5mm. This was left out specifically because too many printers do not support it (looking at you Creality). Just ensure that it is a positive value and that it matches your tramming gauge. 
3.	POWER OFF THE PRINTER. While this is not completely necessary, it serves two purposes. 
*First*, It disables the stepper motors so you can freely move the X and Y axis.
*Second*, It reinforces the fact that this is a purely physical task and removes the thought of making adjustments to this critical value. 
4.	You will now need to move the nozzle through the X and Y Axis and utilize the screws on the bed to bring the nozzle into contact with the gauge that is on the bed. You will want to go around the bed multiple times. Even more laps if you are using a 4 point attachment as each adjustment can have a dramatic effect on the next. A common question is what the resistance should be on the gauge. It really doesn’t matter if you are consistent. You can fine tune this if needed. A light drag is all that is required. 
5.	When you are satisfied, power on the printer and home it again. 
6.	Return to the motion menu and move Z to +.1mm, Y to 100mm, and X to 100mm. 
7.	Slide your gauge between the nozzle and the bed. It should have a similar resistance to step 4. If it is too tight or too loose, you may have a warped bed or moved the Z axis while tramming and will need to repeat all steps. 
8.	If the spot check is correct, Start Printing!

A large emphasis has been placed on the concept of “Squish”. While this helps in visualising the issue, the resulting attempts to fix the issue can become very frustrating for the user. We know that the width of a line is dependent upon the distance from the bed and the volume of plastic extruded. The first value distance (Z-height), we just adjusted. If you were accurate in the setup of the Z axis, there should be no need to adjust the bed for many prints.