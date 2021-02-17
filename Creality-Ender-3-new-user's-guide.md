[[Home]] > [[Guides]] > [[Creality Ender 3 new user's guide]]

This wiki page aims to provide a resource for new users of the Ender 3.

## Assembly
**Be aware** this is one of the cheapest printers on the market right now and comes with typical budget printer complications, like [hard keeping bed level](https://www.reddit.com/r/3Dprinting/comments/9ehw8m/having_a_hard_time_getting_and_keeping_bed_level/), [misplaced nozzle](https://www.reddit.com/r/ender3/comments/9f2tip/received_my_ender_3_today_upon_inspecting_the/) or [issues with tempsensor](https://www.reddit.com/r/3Dprinting/comments/8tdjjh/ender_3_max_temp_error_help_please/). On late 2018 it has been reported about heat related issues with XT60 connectors on the ender 3 and pro version. [More about XT60](https://youtu.be/4yDp9frWkcg?t=110)

It's always a good thing to have some similar experience before buying and know **how to read** a new user guide before posting a ton of questions. Search for answers and come to your **own** conclusion before asking is really a great way to achieve success..

* [Official Assembly Instructions with details](https://www.creality3d.cn/?do_action=action.download&DId=6), [backup link](https://imgur.com/a/V5TC4B4), [/u/Bro_man](https://www.reddit.com/user/Bro_man)
* Check out #0,#5 in the list.
* "Z carriage won’t go on or just too darn tight?" check this out: [https://www.youtube.com/watch?v=vhcEA8PKi5U](https://www.youtube.com/watch?v=vhcEA8PKi5U) #6
* [Building video](https://www.youtube.com/watch?v=HGWiatfAHNI)


## Leveling

For Ender 2 but should work the same with ender 3: [https://www.thingiverse.com/thing:2874536](https://www.thingiverse.com/thing:2874536)

Talks about Auto bed leveling: [https://www.reddit.com/r/3Dprinting/comments/962dyl/ender\_3\_auto\_bed\_leveling/](https://www.reddit.com/r/3Dprinting/comments/962dyl/ender_3_auto_bed_leveling/)
and also check [this](https://www.reddit.com/r/3Dprinting/wiki/newguideender3#wiki_misc_mods)

Updated step by step bed leveling guide for BL Touch (https://www.thingiverse.com/thing:3564695)

## Firmware/Flash

videoguide about flash/firmware: [https://www.youtube.com/watch?v=fIl5X2ffdyo](https://www.youtube.com/watch?v=fIl5X2ffdyo)

textbased flashguide: [here](https://letsprint3d.net/2018/07/22/guide-how-to-flash-a-bootloader-on-melzi-boards/)

[/u/remarkless](https://www.reddit.com/user/remarkless) used a pi instead of a arduino, check out this [howto](https://www.fission3d.com/single-post/2017/10/17/Flash-Bootloader-and-Install-Firmware-With-PI) 

/u/fabiustus provided a [youtube video](https://www.youtube.com/watch?v=hbX8Qu-QLnI) to flash the Ender Bootloader with a Raspberry Pi. (works great)

## Filament

Don't try print over 240°C according to this thread: [https://www.reddit.com/r/3Dprinting/comments/95rydc/ender\_3\_users/](https://www.reddit.com/r/3Dprinting/comments/95rydc/ender_3_users/)

_For more information about acceptable PTFE temperatures see the [PTFE Temperatures](https://github.com/3DprinterDiscord/wiki/wiki/PTFE-Temperatures) page._

Filament stuck or hotend won't extrude? [check out this video](https://www.youtube.com/watch?v=-vH_spN5wyw)

## Printing
### Analyzing Prints

* [/u/TPJ_)](https://reddit.com/u/TPJ_) "Bookmark this and read it hourly" ([https://www.simplify3d.com/support/print-quality-troubleshooting/](https://www.simplify3d.com/support/print-quality-troubleshooting/))
* if you are a non-reading generation, you can ask [these guys](https://www.reddit.com/r/fixmyprint) for help, they're going to want to know print speed, filament type, layer height, so they can help you find tune settings. I recommend that you should contribute something to them for their advice.
* If you have the perfect settings in Cura, [please share it](https://www.reddit.com/r/3Dprinting/comments/9e3ixf/share_your_cura_settings/) to [avoid this](https://www.reddit.com/r/3Dprinting/search?q=ender%203%20cura&restrict_sr=1&sort=relevance)

### Settings

* sometimes the time may vary in the slicers software, 40min can be 1h [according to this](https://www.reddit.com/r/3Dprinting/comments/9bi9n6/creality_ender_3_cura_questions/)
* [/u/Talkurt)](https://www.reddit.com/user/Talkurt) used SiePie's mini settings with 0,2nozzle, but there is a [list of settings here](https://www.3dprintedtabletop.com/resources/3d-printing-profiles/), you can check out the result [over here](https://www.reddit.com/r/3Dprinting/comments/996d75/ender_3_with_a_02_nozzle_and_siepies_mini/)

### Maintenance

* its not wrong using acetone to clean the bed [more about it here](https://www.reddit.com/r/3Dprinting/comments/8obisp/protip_from_a_noob_dont_use_acetone_on_the_ender/)
* check chapter building about Z carrage and also #0 and #6
* to clean the nozzle it work ok to heat up to 200C and using a envelope to pull/push plastic to its middle and then extrude to remove.

## Some Important Mods

* UPGRADED COOLING FAN ([https://www.thingiverse.com/thing:2759439](https://www.thingiverse.com/thing:2759439))
* Z-MOTOR SPACER ([https://www.thingiverse.com/thing:2925230](https://www.thingiverse.com/thing:2925230)) (also look at #1)
* BOWDEN CLIPS ([https://www.thingiverse.com/thing:2994683](https://www.thingiverse.com/thing:2994683))
* ANTI-SNAG ENDCAP ([https://www.thingiverse.com/thing:2940855](https://www.thingiverse.com/thing:2940855))

## Some Important Information

* "The hotend bowden coupler is weak and has a tendency to let the PTFE  tube slip. This can cause underextrusion because of a blob forming above  the entry to the hotend. Should be replaced with a better quality *4mm OD, 10mm thread straight through PTFE coupler" -* [/u/desrtfx](https://www.reddit.com/user/desrtfx)
   example of the issue: [video](https://g.redditmedia.com/x2MUQH8cbrmYI-HCetLAxqJFVbbmg3MDf8ilIpG1Z2Y.gif?fm=mp4&mp4-fragmented=false&s=16099641f5042522b61db34e22bb4562)
* "Many people have reported that the X-gantry is not perpendicular to the frame. [This comment](https://www.reddit.com/r/3Dprinting/comments/8ud5o6/x_axis_not_straight/e1er9lo/) explains how to adjust this gantry and to get it perpendicular to the frame. *" -* [/u/desrtfx](https://www.reddit.com/user/desrtfx)
*  calibration guide: "[extruder E-step and extrusion multiplier calibration](https://mattshub.com/2017/04/19/extruder-calibration/). It's the key to accurate tolerances and beautiful surfaces. " - /u/JohnEdwa 

## Replacement Parts
*This part will only show necessary replacement parts to get your printer up and running again*

* ADJUSTABLE X-ENDSWITCH MOUNT: ([https://www.thingiverse.com/thing:2886996](https://www.thingiverse.com/thing:2886996))
* ADJUSTABLE Y-ENDSWITCH MOUNT: ([https://www.thingiverse.com/thing:2879245](https://www.thingiverse.com/thing:2879245))
* ADJUSTABLE Z-ENDSWITCH MOUNT: ([https://www.thingiverse.com/thing:2725795](https://www.thingiverse.com/thing:2725795))
* BED WIRE STRAIN RELIEF: ([https://www.thingiverse.com/thing:2958812](https://www.thingiverse.com/thing:2958812))
* BELT TENSIONER: ([https://www.thingiverse.com/thing:2986144](https://www.thingiverse.com/thing:2986144))
* FANS, ALL IS 24V, SIZE 40X10MM
* 4-START 8MM TRAPEZOID THREAD T NUTS
* METAL-FRAME: ([https://openbuildspartstore.com/v-slot-linear-rail-1/](https://openbuildspartstore.com/v-slot-linear-rail-1/))
* FLEXIBLE COUPLING 5MM*8MM: ([https://openbuildspartstore.com/components/](https://openbuildspartstore.com/components/))
* 8MM LEAD SCREW ([https://openbuildspartstore.com/8mm-metric-acme-lead-screw/](https://openbuildspartstore.com/8mm-metric-acme-lead-screw/))
* NUTS  ([https://openbuildspartstore.com/nuts/](https://openbuildspartstore.com/nuts/))
* SCREWS  ([https://openbuildspartstore.com/screws/](https://openbuildspartstore.com/screws/))
* PULLEYS AND BELTS  ([https://openbuildspartstore.com/pulleys-belts/](https://openbuildspartstore.com/pulleys-belts/))
* STRONGER BED SPRINGS ([https://www.amazon.com/FYSETC-Motherboard-Accessories-Compression-Creality/dp/B07GXC1G2B](https://www.amazon.com/FYSETC-Motherboard-Accessories-Compression-Creality/dp/B07GXC1G2B))

## Some Other Mods (#2)

* EXTENDED EXTRUDER ARM ([https://www.thingiverse.com/thing:2492903](https://www.thingiverse.com/thing:2492903))
* EXTRUDER TOP-MOUNTING ([https://www.thingiverse.com/thing:3029012](https://www.thingiverse.com/thing:3029012))
* CABLE CHAIN ([https://www.thingiverse.com/thing:2920060](https://www.thingiverse.com/thing:2920060))
* LCD COVER ([https://www.thingiverse.com/thing:2858209](https://www.thingiverse.com/thing:2858209)) #3
* LCD CABLE TIDIER ([https://www.thingiverse.com/thing:2880021](https://www.thingiverse.com/thing:2880021))
* TOOL HOLDER ([https://www.thingiverse.com/thing:3057351](https://www.thingiverse.com/thing:3057351))
* PI CASE ([https://www.thingiverse.com/thing:2887348](https://www.thingiverse.com/thing:2887348))
* BASE SHELF ([https://www.thingiverse.com/thing:2929018](https://www.thingiverse.com/thing:2929018))
* ~~FILAMENT GUIDE ([https://www.thingiverse.com/thing:2917932](https://www.thingiverse.com/thing:2917932))~~
* ~~FILAMENT GUIDE AT Z SCREW ([https://www.thingiverse.com/thing:2894097](https://www.thingiverse.com/thing:2894097))~~
* BETTER FILAMENT GUIDE WITH BALL BEARING ([https://www.thingiverse.com/thing:3052488](https://www.thingiverse.com/thing:3052488))
* EXTRUDER DRIVE SPRING TENSION FIX ([https://www.thingiverse.com/thing:3066664](https://www.thingiverse.com/thing:3066664))
* ENDCAP / BELT CAP ([https://www.thingiverse.com/thing:2914343](https://www.thingiverse.com/thing:2914343))
* BELT TENSIONER ([https://www.thingiverse.com/thing:2986144](https://www.thingiverse.com/thing:2986144))
* DIRECT DRIVE ([https://www.fargo3dprinting.com/products/ender-3-direct-drive-upgrade-kit/](https://www.fargo3dprinting.com/products/ender-3-direct-drive-upgrade-kit/))

## Miscellaneous Mods

* ~~MOUNTED SPOOL ROLLER ([https://www.thingiverse.com/thing:2587566](https://www.thingiverse.com/thing:2587566))~~
* BETTER SPOOL HOLDER - FILLER ([https://www.thingiverse.com/thing:3020026](https://www.thingiverse.com/thing:3020026))
* ABL SN04 setup ([https://www.thingiverse.com/thing:3234562](https://www.thingiverse.com/thing:3234562)) and [and more info here](https://pastebin.com/raw/1AhXLEgA)

## Other Advice

\#0 [/u/Nocturnx](https://reddit.com/u/Nocturnx) recommends When building the printer, tighten the eccentric nuts underneath the bed to align the bed and prevent wobble..

\#1 [/u/desrtfx](https://www.reddit.com/user/desrtfx) recommends the adjustable Z motor mount. [https://www.thingiverse.com/thing:2959991](https://www.thingiverse.com/thing:2959991)

\#2 [/u/desrtfx](https://www.reddit.com/user/desrtfx) suggests his repo at [https://www.thingiverse.com/desrtfx/collections/ender-3](https://www.thingiverse.com/desrtfx/collections/ender-3) and also [https://www.thingiverse.com/mazjed/collections/ender-3](https://www.thingiverse.com/mazjed/collections/ender-3)

\#3 [/u/desrtfx](https://www.reddit.com/user/desrtfx)  recommends convering kit for microSD slot to SDcard [https://www.thingiverse.com/thing:2970035](https://www.thingiverse.com/thing:2970035)

\#4 [/u/desrtfx](https://www.reddit.com/user/desrtfx)  recommends using the supplied binder clips if the new version was delivered with a removable bed.

\#5 /u/JohnEdwa highly recommend taking the spool off the top of the printer and lowering the "Outer Wall Jerk" setting in your slicer to 10. 

\#6 /u/oldcrow can confirm this also works well for the wheel assemblies on bed too. 

## STUFF NOT SORTED YET..
* calibration... https://www.reddit.com/r/3Dprinting/comments/9c8zab/ender_3_first_prints_help_with_calibration_and/
* tune slicing settings... https://www.youtube.com/watch?v=3yIebnVjADM&t=455s
* dial in retraction... https://old.reddit.com/r/3Dprinting/comments/8a1sxy/how_to_dial_in_your_retraction_settings/
* replacement fans https://www.reddit.com/r/3Dprinting/comments/9cdiw6/replacement_fans_for_ender_3/