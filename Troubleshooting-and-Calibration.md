[[Home]] > [[Guides]] > [[Troubleshooting and Calibration]]

This page is about printer troubleshooting and calibration. A more in-depth introduction is needed.

This page is incomplete. You can help by expanding upon it. For more details on how to contribute to this wiki see the [how to contribute](https://github.com/3DprinterDiscord/wiki/wiki/How-to-contribute-to-this-wiki) page.|
:--:|

*****

## First Steps 

It will help you to have a basic understanding of the parts of your 3D printer and how it works. 

 * [50 parts in 5 minutes](https://www.youtube.com/watch?v=KZi3esvQ02w) This video helps you get to know the parts of your machine, so you know what you're talking about! :) 

 * [Your hot end explained](https://www.youtube.com/watch?v=OzRAVkXjw3I). This one help you understand how one of the most important parts of your printer (and likely the one you'll encounter most of your issues with) works, and how to treat it well. :) 

## Troubleshooting


These guides can help you identify and solve any issues you're experiencing:

* rigid.ink [poster](https://www.reddit.com/r/3dprinting/comments/ckoi24/_/)

* Ultimaker [Visual Troubleshooting Guide](https://support.3dverkstan.se/article/23-a-visual-ultimaker-troubleshooting-guide) 

* Simplify 3D [Visual Troubleshooting Guide](https://www.simplify3d.com/support/print-quality-troubleshooting/)

* RepRap Wiki [Pictorial Troubleshooting Guide](http://reprap.org/wiki/Print_Troubleshooting_Pictorial_Guide) and [Descriptive Troubleshooting Guide](https://reprap.org/wiki/RUG/Pennsylvania/State_College/Trouble_Shooting_Guide), these are a bit more technical/ advanced

* all3DP [common problems](https://all3dp.com/1/common-3d-printing-problems-troubleshooting-3d-printer-issues/)

* It's also worthwhile seeking information from the manufacturer of your machine.

* You can try searching for similar issues that other folk have experienced in the following communities: /r/3Dprinting, /r/FixMyPrint, the [3D Printers Discord](https://discord.gg/huvWHBq)

### Solutions for specific issues 

![](%%Wiki-BeginnersTroubleshooting-LevelingPoster%%)

Full-resolution printable copy can be found [here](https://www.reddit.com/r/3dprinting/comments/cg3g6g/_/). 

* **Tramming** (Levelling) is by far the most common reason for prints failing. The following guides will assist you: 
  * [Infographic/Poster](https://www.reddit.com/r/3dprinting/comments/cg3g6g/_/)
  * [Visual reference](https://www.reddit.com/r/3dprinting/comments/bb60k9/_/)
  * [Video](https://www.youtube.com/watch?v=RZRY6kunAvs&feature=youtu.be)

* **Clearing clogs** 
  * [Video](https://www.youtube.com/watch?v=g8uvh6kvr54&feature=youtu.be)
  * [Video](https://www.youtube.com/watch?v=c03P3UNRoFE&t=26s)
  * [Video](https://www.youtube.com/watch?v=OzRAVkXjw3I)

* **Under-extrusion** if you see this issue (described in the above image guides) check for the following: 
  * Incorrect filament diameter set in the slicer
  * Mismatched volumetric extrusion settings between printer and slicer (whether extrusions are written/read in distance (mm) or volume (mm³))
  * Printing too cold (note that optimal temperatures can vary even within brand and material)
  * Extruder hobb getting gummed up so it no longer grips the filament well
  * Incorrect tension on extruder leading to insufficient grip (can be due to a broken extruder arm)
  * Loose hobb set/grub screw (motor spins but the hobb slips)
  * Resistance on the filament, if the spool doesn't spin freely enough or something else holding the filament back
  * Coasting with too high coasting volume set in slicer
  * Partially clogged nozzle
  * E-steps needing [calibration](https://letsprint3d.net/2019/06/15/how-to-calibrate-the-extruder-steps-ender-3-5-cr-10/) (note that this can mask other causes, and most non-DIY printers (including kits) already have this correctly calibrated)
  * Stepper motor driver dying
  * Glitching stepper motor connections
  * Moisture in filament (you will likely hear popping in the hotend. maybe not technically underextrusion, but looks similar)

## Calibration

Once your printer is functional it's time to start calibrating! 

* Let's Print 3D has a great written guide about [5 Calibration Tests to Achieve the Perfect 3D Prints](https://letsprint3d.net/2017/04/09/calibration-achieve-perfect-3d-prints)

* Hobby Hoarder has a good video explaining [how to calibrate a 3D printer and first things you should print](https://www.youtube.com/watch?v=qddYsbHawno&feature=youtu.be)

* Triffid Hunter has made a nice [calibration guide on the reprap wiki](https://reprap.org/wiki/Triffid_Hunter%27s_Calibration_Guide)

* Desi Quintan's guide on tuning flow rate (or extrusion multiplier in some slicers): [Calculating flow rate for your 3D slicer](http://www.desiquintans.com/flowrate)

* Musings on [retracts](https://www.sublimelayers.com/2016/10/some-musings-on-retracts.html)

* Improved [Temperature Tower Script](https://www.reddit.com/r/3Dprinting/comments/cx49y8/ive_made_an_improved_temp_tower_script_for_cura/)

## Seeking help

If the above suggestions don't solve your issue then it's time to seek help from the community: 

* This [video](https://www.youtube.com/watch?v=Y8WlB8wUHuU&feature=youtu.be) is a great overview on how to seek help with prints. 

* The best places to ask for help are here on /r/3Dprinting, /r/FixMyPrint, the [3D Printers Discord](https://discord.gg/huvWHBq). When asking for help be sure to provide the following:

  * A highly descriptive title (even if you don't know exactly what everything is officially called, please do your best to describe the issue in plain English. This not only helps you get the help you want, but also helps the rest of the community by keeping the sub searchable, so others can benefit from the help you receive.)

  * [Clear photos of the issue](https://www.reddit.com/r/3dprinting/comments/fg1cw6/_/), screengrabs of the layer view in your slicer, screengrabs of the model itself.

  * A description of what the machine was doing as it produced this issue. 

  * Your basic settings such as: nozzle and bed temperature, speed, nozzle/line width and later height, the printer you're using and the material you're printing in. Or better yet, a screengrab or an export of your settings (you can upload files free without an account [here](https://www.file.io/))

  * Any other information you think could be relevant such as modifications or hypotheses. 


## Specific Printer Guides

* Guide for new [Creality Ender 3](https://github.com/3DprinterDiscord/wiki/wiki/Creality-Ender-3-new-user's-guide) Owners (contains advice, mods, and more)

* [Flashforge](https://store.flashforge.com/support-center/finder/) Resources

* Critical safety upgrades for an [Anet A8](https://letsprint3d.net/2018/05/30/critical-safety-mods-upgrade-anet-a8/)