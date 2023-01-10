# Overview

Newcomers and veterans of hobbyist 3d printing alike often use the terms "z level" "ABL" "homing", "tramming", "leveling" etc. more or less interchangeably, and -- speaking from personal experience -- confuse themselves in the process often enough. This article is an attempt to define terms broadly and clear up some common confusions and misconceptions

## Z homing

Z homing is the most basic task in making sure that your first layers actually have the right height. Ideally, if you home your machine,
the coordinates the machine _thinks_ it has reached correspond with reality. Since 3d printers commonly use *open loop* controls (this means: the machine does not provide any feedback whether a Z height of 0.2 is actually reached, the firmware just tells the motor(s) to move so that if nothing weird happened since the last homing, it will end up at a height of 0.2

For Z homing to work well, you need a precise way to stop the axis at a defined point. This alone does not mean the nozzle is homed: If you have a mechanical endstop, it needs to be at the right position; if you use a Z probe, the machine needs to know the offset between the trigger point of the probe and the tip of the nozzle. Otherwise the assumed 0 point will be off and your first layers will suffer. To get good first levels, you need to _zero out your nozzle height_.

## Zeroing the nozzle

I am explaining the most simple way to do these that I am aware of. Simple means: Can be done without specialized tools, and requires little more than the printer at hand.

### with a mechanical endstop

1. Move your print head to the center of the bed with some distance to the bed.
2. adjust your bed mount so that there _will be_ a slight gap between the nozzle and bed when it hits the endstop
3. slowly and evenly adjust the bed mount posts until the nozzle just touches the bed ever so slightly. Adjust all three or four bed mounts at the same time, but with very small adjustments. On an Ender 3 style bed, a full turn of the bed adjustment wheels amounts to 0.7mm. Do quarter turns at first, then smaller ones later.

### with a Z probe

1. Move the print head so that the probe is above the center of the bed with some distance to the bed. Since most Z probes are offset from the printhead, this means the nozzle is likely a bit to the side.
1a. If you have a probe that needs to be deployed or attached, do that now.
2. manually and slowly lower the nozzle until it just touches the bed
3. Check the probe being triggered (usually with the M119 command on a console, or by checking whether a light on the probe turned off or on, or by checking the probe state in a web interface)
4. slowly raise the z probe in 0.1mm steps until the probe does not trigger anymore
5. slowly lower the probe in 0.05mm steps until the probe triggers again
6. slowly raise the probe in 0.02mm steps until the probe does not trigger anymore
7. slowly lower the probe in 0.02mm steps until the probe triggers again
8. Check the Z coordinate your printer reports (M114 command or web UI). This value is the Z offset of the probe. In Marlin, you use M851 and set the negative of this value as your Z probe. So if the distance is 5.22, the Z offset for Marlin is -5.22

Some Firmware versions have Z offset wizards or macros that allow you to do this more automatically. I find it helps to understand the manual process before trying automatic processes.

So now we have the nozzle zeroed out but when moving around the build area, there may still be inconsistencies in the Z distance compared to the homing point. There are three  possible reasons for this: Frame out of square, bed plate or print head gantry skewed, or bed is warped.

## Squaring your frame

A lot of intractable performance issues go back to a frame that is not square. This means that parts of the printer frame that _should_ connect in a right angle, don't. They are _skewed_ or out of square. You can check the squareness of your printer frame with a carpenters square. Often, building on a flat surface like a marble kitchen top will help building square, but other tools like 1-2-3 blocks also can help. Especially with cheaper printers, it's also possible that the end cuts of the extrusion pieces used aren't at a right angle or that the extrusion itself is twisted and warped. Unless you have a metal machining workshop, your options to get a square frame with cheap parts are highly restricted. Especially with box style printers, a square frame is important so your print head gantry is not skewed.

A simple way to check the squareness of your printer is to check whether the diagonals of the square or rectangle you are building have the same corner-to-corner distance. If you don't have carpenters squares or 1-2-3 blocks, measure those diagonals. if one is longer than the other, then the top corner of the longer diagonal must be moved _inwards_. In the diagram below, we see a highly exagerrated skewed box from the side. Moving the left and right extrusions to the right straightens the frame. Don't forget to remeasure both diagonals after every adjustment.

```
              ==>

.--------.         .--------.
 \        \        |        |
  \        \       |        |
   ´--------´      '--------'
```


## Skewed print head gantry

Especially on I3 style bedslinger printers, it's often an issue that the X gantry that spans the printer and moves up and down is not square with the frame. The original Prusa i3 uses top-frame-ramming to square the frame, but you need a rigid frame for that, dual individual Z motors, and proper firmware support (to reduce acceleration and possibly motor current during the ramming procedure to avoid damaging anything, and optionally to detect motor stalling). This works on the original Prusa i3 because the frame is cut from steel and it's guaranteed that the outer frame is square to begin with. On a printer with a frame built from extrusions, you would need to make sure the frame is square first.

Another option is to assume your bed is level. Then you can put two spacers (1-2-3 blocks or soda cans work) on the left and right of the bed and gently turning the gantry down until the gantry rests evenly on both spacers. Note that if you squared your gantry against the top of the frame as described in the method above, you may want to _adjust the bed_ so it's parallel to the gantry rather than messing with gantry height.

On a single Z I3 gantry style printer like the Ender 3, you may need to loosen the eccentric nut on the far side of the X gantry (the side that rides freely on the extrusion, far from the Z leadscrew) to allow adjustment of the X gantry. Don't forget to tension this eccentric nut after you squared the gantry!

Note: You may need to re-do zeroing the nozzle after squaring the gantry since the reference points will likely have moved

### auto-tramming the Gantry
If you have two independent Z motors, various firmwares support auto tramming the gantry, either by the top ramming procedure outlined above, or by using an independent endstop per Z motor (top or bottom). This requires some flexibility in the leadscrew assembly to avoid binding during adjustment, and it requires both Z endstops to trigger at the same time. It may be more trouble than its worth to set up a working version of this. You can also use the Z probe to probe to either side of the bed for the same effect, which may work better. The best solution is to have a stable and rigid build where the gantry cannot go out of tram, and can easily be trammed with the machine off against the frame in case of maintenance, accidents, or changes to the system.

## Leveling the bed

Leveling the bed is one of the critical processes preparing a printer for successful prints. [TODO: Add Link to Billies Bed Leveling Infographic]. With zeroing the nozzle, we made sure that Z homing is applicable for _one point_. With squaring the gantry, we made sure that Z homing is applicable for _one axis_. With bed leveling we make it applicable across the whole printable area (with the exception of warped beds, see below). 

### spring mounted beds

There are many bed level instructions out there, here is how I do it on a typical spring mounted bed with 3 or 4 mounts.

1. Home Z with the nozzle being above one of the bed adjustment mounts. Make sure that Z is zeroed out at that point as described above.
2. In clockwise order move the nozzle up, move it above the next bed adjustment mount, and slowly command the nozzle to just touch the bed or until it hits the 0.0 coordinate.
3a if the nozzle touches the bed, and the coordinate is not 0 yet, check the shown Z coordinate and adjust the bed so much that it should be a smidge under zero. Since M4 bolts have a pitch of 0.7mm, if your Z shows 0.38 when it touches the bed, move the bed down by turning the adjustment wheel two thirds. Move the Z down slowly until it hits 0.0 coordinate. It should now have a slight gap between the nozzle and bed if you calculated the amount correctly. Continue with 3b. Otherwise repeat 3a until the bed is a bit below the nozzle when the 0.0 coordinate is reached.
3b. There should be a small gap between the bed and the nozzle. Turn the bed adjustment mount so the bed moves up a little, until it just touches the nozzle
4. repeat for all other bed adjustment mounts
5. repeat the proces twice (you go around three times)
6. zero out the nozzle again.

Some firmware has assistants to support this process. As above, I prefer to understand the manual process before relying on automation.


### hard mounted beds

Some printers have hard mounted beds. This is to avoid the negative impact of springs on the bed being level, but it means you need tools to adjust the bed. It generally leads to a levelled bed staying level longer.


### Side note: 3 point bed mounts vs. 4 point bed mounts

A lot of cheap printers have 4 bed mounts to adjust, whereas ideally there would be only three points to adjust to avoid overconstraining. Overly aggressive adjustment of bed mounts during bed leveling can warp your bed.

### Side note: Actual Auto Bed Leveling

Box style printers with a moving bed that is driven by three or four independent motors can be levelled automatically homing Z, probing near the pivot points of the bed, doing some funky maths, and adjusting the independent motors to correct for the different dive heights when probing. Since this moves the bed plane, it needs to be followed by another bed homing.

### Side note: Leveling vs tramming

Machinists will not stop telling you that "leveling" is the wrong term because that usually means stuff is parallel to the floor, whereas tramming is making sure things are parallel in relation to each other. Smile, nod, and move on. The war has been fought and lost, people call it bed leveling and will continue to do so for the unseen future.

## Mesh Bed Compensation

Mesh bed compensation is a software approach to deal with warped beds. Some beds are cheaply made and deform when heated, others are cheaply machined and lack a uniform surface, some have combinations of these. The effect of this is that usually you have a lower or higher bed center, and other valleys and mounds across the bed surface. With a Z Probe you can measure a number of points on the bed, have the firmware compare where the probe triggers, and thus build a height map of the bed. You can then command the printer to adjust Z height according to this height map. This will alleviate issues with a warped or uneven bed. This mesh bed compensation optionally fades out over a couple millimeters, so your print top will be dimensionally correct.

Your frame needs to be as square as possible, your gantry parallel to the bed, and your Z properly zeroed out at one of the mesh bed compensation points for Mesh bed compensation to do only what's needed, and not more. Constant Z movements will cause additional wear on the Z motion system and can be it's own source for slower prints and reduced precision, so it's best to avoid Mesh Bed Compensation if possible.

### Side note: Marlins Unified Bed Leveling

Marlins Unified Bed Leveling combines two different compensation strategies: three point probing to find the bed skew (if any), and mesh bed combination. 