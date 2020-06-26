If you're new around here, welcome! We thought we'd put a few links together to springboard your foray into the fabulous (and sometimes frustrating!) world of 3D printing. :)

*****

## Why 3D Printing?  
3D printing (a.k.a Additive Manufacturing) is now pretty well established in industry as a prototyping tool, and is becoming more common as a process for creating finished custom or low-run parts. 

In the home, printers can be a marvelous tool for solving practical household problems for example by repairing items, or creating new items that are fully customised for their position or use case. They also can be used for fun, and are popular for making tabletop gaming minis, and toys. 

For inspiration you can browse [#showcase-gallery](https://discord.gg/kse9EVt) in the 3DPrinters Discord Server.

***** 

## Getting started with 3D Printing

The various [types](https://github.com/3DprinterDiscord/wiki/wiki/Types-of-Printing) of [3D printing technologies](https://en.wikipedia.org/wiki/3D_printing) all create real-world three-dimensional objects from digital models via the addition of material. These processes are able to produce novel structures that other manufacturing techniques cannot. Usually the 3D printing process looks like this:

1. Get a digital 3D model (by [downloading](https://github.com/3DprinterDiscord/wiki/wiki/Printing,-Model-Hosting-and-Design-Services) or [making](https://github.com/3DprinterDiscord/wiki/wiki/Making-Models-for-3D-Printing) one)

2. [Slice](https://github.com/3DprinterDiscord/wiki/wiki/Slicers) it (use a program to generate instructions for the printer)

3. Print it (and troubleshoot it)

4. [Post-process](https://github.com/3DprinterDiscord/wiki/wiki/Post-Processing) it (remove support material, clean up areas, paint etc)

*****

## Where to get a model printed

If you don't want to buy a printer (and you just want to have something printed), you can engage the help of a 3D printing service. Some popular choices include:  

* [This list of Redditors](https://docs.google.com/spreadsheets/d/1FtwGUGyPRPvQ1yR0SLWi9XxDEKPjot3C8M-1Ra4rj0w/edit#gid=337255280) who offer print services via /r/3DPrintMyThing

* [Shapeways](http://www.shapeways.com/)

* [Sculpteo](http://www.sculpteo.com/en/)

* [3D Hubs](https://www.3dhubs.com/) 

For a full list of service-providers (including design and model hosting services), please see the [Services](https://github.com/3DprinterDiscord/wiki/wiki/Printing,-Model-Hosting-and-Design-Services) page.

***** 

## What printer to get
 
If you're totally new to printing, the best place to ask for help when deciding what  printer is right for you is our [#what-printer-should-i-buy](https://discord.gg/2u2S6Q2) channel.
 
Generally personal printers come in two main categories;  

1. [FFF](https://github.com/3DprinterDiscord/wiki/wiki/Types-of-Printing#fff) (sometimes called FDM) printers are best suited to larger objects and functional parts and work a like a like a hot glue gun that moves around, [extruding](https://github.com/3DprinterDiscord/wiki/wiki/Extruders) plastic [filament](https://github.com/3DprinterDiscord/wiki/wiki/Filaments) and building up an object layer by layer.

2. [DLP](https://github.com/3DprinterDiscord/wiki/wiki/Types-of-Printing#dlp) (Layer Masking) printers are best suited to extremely detailed prints, and use light to cure [resin](https://github.com/3DprinterDiscord/wiki/wiki/Resin) in layers, masking it with an LCD screen. 

There are, however, many other types of 3D printing technologies, which are [explained here](https://github.com/3DprinterDiscord/wiki/wiki/Motion-Systems).


***** 

## Where to find models  
If you don't want to make your own models to print, there are many sites that host models for download. The more popular ones are: 

* [Thingiverse](https://www.thingiverse.com/): biggest model host, often buggy

* [My Mini Factory](https://www.myminifactory.com/): free and paid models, guaranteed to print

* [GrabCad](https://grabcad.com/): functional/ technical models

* [YouMagine](https://www.youmagine.com/): Open source models

* [pinshape](https://pinshape.com/) free and paid models

* [yeggi](https://www.yeggi.com/) 3D model aggregator/search

* [Cults](https://cults3d.com/) free and paid models, also offer design and print services 

* [CGTrader](https://www.cgtrader.com/) free and paid models, not all of them made to be printed

A community-curated list of model host services can also be found on the [services](https://github.com/3DprinterDiscord/wiki/wiki/Printing,-Model-Hosting-and-Design-Services) page. 

The [RepRap foundation](https://reprap.org/wiki/Printable_part_sources) also keeps a list of printable model-host services [here](https://reprap.org/wiki/Printable_part_sources).

When selecting a model you need to ensure they are manifold, here's an [explanation](https://www.instructables.com/id/Non-manifolds-Your-Worst-3D-Printing-Nightmare/) of what that means and [guide](https://www.sculpteo.com/blog/2017/10/18/how-to-fix-non-manifold-geometry/) on fixing them. You can also try free, automated services such as [Netfabb](https://service.netfabb.com/)
***** 

## Material Choices 

When you are just starting out with FFF 3D printing PLA is the recommended choice. It's very easy to work, relatively strong, with and comes without many of the safety concerns of other materials. A deeper discussion of materials can be found [here](https://github.com/3DprinterDiscord/wiki/wiki/Materials).

If you are starting on a resin printer, check out our [Resin Info](https://github.com/3DprinterDiscord/wiki/wiki/Resin) page. 

***** 

## Slicers

Slicing software takes a 3d model and turns it into instructions for the 3D printer. The instructions are generally exported in GCode which essentially is a list of locations to move to, amount of filament to extrude, etc. 

The popular choices for slicing software are: 

* [Ultimaker Cura](https://ultimaker.com/software/ultimaker-cura): free, open source, highly customisable.  [Getting Started](https://ultimaker.com/en/blog/33422-get-started-with-cura-a-quick-guide), [Full Manual](https://ultimaker.com/en/resources/52340-quality)

* [Prusa Slicer](https://www.prusa3d.com/prusaslicer/) (Based on [Slic3r](https://slic3r.org/)),  [Beginning with Prusa Edition (old version)](https://blog.prusaprinters.org/slic3r-prusa-edition-beginners-guide/)

There are, however, many other options, most of which are discussed [here](https://github.com/3DprinterDiscord/wiki/wiki/Slicers)

Be sure to check the layer preview to see if it makes sense in your slicer before printing (no unsupported overhangs, no parts missing, etc). More info on the [Slicers Page](https://github.com/3DprinterDiscord/wiki/wiki/Slicers)

***** 

## Printing and Troubleshooting

Follow your manufacturer's instructions in setting up your printer and starting your first print. It's a good idea to print a test print first (usually printers come with one). 

If it succeeds congrats on your first print! You can now start slicing and printing your own models or some [calibration prints](https://letsprint3d.net/2017/04/09/calibration-achieve-perfect-3d-prints/)

If your print fails you can begin troubleshooting. 


[This video](https://www.youtube.com/watch?v=KZi3esvQ02w) helps you get to know the parts of your machine, so you know what we're talking about! :) 


By far the most common reason for prints failing is an issue with **levelling/tramming**:

![](%%Wiki-BeginnersTroubleshooting-LevelingPoster%%)

Full-resolution printable copy can be found [here](https://www.reddit.com/r/3dprinting/comments/cg3g6g/_/). 

This [visual reference](https://www.reddit.com/r/3dprinting/comments/bb60k9/_/), and this [video](https://www.youtube.com/watch?v=RZRY6kunAvs&feature=youtu.be) may also help.

**Once you have your prints sticking and printing**, these guides can help you identify and solve any other issues you're experiencing:

* Our [Troubleshooting and Calibration wiki page](https://github.com/3DprinterDiscord/wiki/wiki/Troubleshooting-and-Calibration)

* A Printa Pro [PrintaGuide](https://www.aprintapro.com/printaguide)

* rigid.ink [poster](https://www.reddit.com/r/3dprinting/comments/ckoi24/_/) and [visual guide](https://rigid.ink/pages/ultimate-troubleshooting-guide)

* Matterhackers [Troubleshooting Guide](https://www.matterhackers.com/articles/3d-printer-troubleshooting-guide)

* Simplify 3D [Visual Troubleshooting Guide](https://www.simplify3d.com/support/print-quality-troubleshooting/)

* Ultimaker [Visual Troubleshooting Guide](https://support.3dverkstan.se/article/23-a-visual-ultimaker-troubleshooting-guide) 

* RepRap Wiki [Pictorial Troubleshooting Guide](http://reprap.org/wiki/Print_Troubleshooting_Pictorial_Guide) and [Descriptive Troubleshooting Guide](https://reprap.org/wiki/RUG/Pennsylvania/State_College/Trouble_Shooting_Guide), these are a bit more technical/ advanced

* It's also worthwhile seeking information from the manufacturer of your machine.

* You can try searching for similar issues that other folk have experienced in the following communities: /r/3Dprinting, /r/FixMyPrint, the [3D Printers Discord](https://discord.gg/huvWHBq)

**If the above suggestions don't solve your issue** then it's time to seek help from the community: 

* This [video](https://www.youtube.com/watch?v=Y8WlB8wUHuU&feature=youtu.be) is a great overview on how to seek help with prints. 

* The best places to ask for help are here on the [3D Printers Discord](https://discord.gg/huvWHBq), /r/3Dprinting, /r/FixMyPrint. When asking for help be sure to provide the following:

 * A highly descriptive title (even if you don't know exactly what everything is officially called, please do your best to describe the issue in plain English. This not only helps you get the help you want, but also helps the rest of the community by keeping the sub searchable, so others can benefit from the help you receive.)

 * Photos of the issue, screengrabs of the layer view in your slicer, screengrabs of the model itself.

 * A description of what the machine was doing as it produced this issue. 

 * Your basic settings such as: nozzle and bed temperature, speed, nozzle/line width and later height, the printer you're using and the material you're printing in. Or better yet, a screengrab or an export of your settings (you can upload files free without an account [here](https://www.file.io/))

 * Any other information you think could be relevant such as modifications or hypotheses. 


*****

## Post Processing

Most prints need some work after they come off the printer to turn them into a finished part. Supports need to be removed, and surfaced may need to be smoothed. Here are some tutorials:

* [How to finish 3D Prints guide](https://letsprint3d.net/2017/09/19/guide-how-to-finish-3d-prints/)

More info on the [Post Processing](https://github.com/3DprinterDiscord/wiki/wiki/Post-Processing) page

***** 

## How to make models 

Can't find what you want online? Why not design and make it? Model-making software is split into 4 main categories, depending on your goal: 

![](%%Wiki-ModelMaking-OverviewPoster%%)

Full-resolution, printable copy [here](https://www.reddit.com/r/3Dprinting/comments/d8n88x/made_another_infographic_for_3d_printing_this_one/)


These are just the top picks, model making is discussed in more depth on the [Making Models](https://github.com/3DprinterDiscord/wiki/wiki/Making-Models) page

*****

## Further Info

More communities: 

* /u/Devtholt keeps a [Multireddit](https://old.reddit.com/user/Devtholt/m/3d_printing/) of all 3d printing subreddits including some specifically for help, or tailored to certain printers or printer manufacturers. Also has some subs that are related to 3D printing peripherally, such as /r/lasercutting and /r/CNC
 
* 3D Printers [Discord](https://discord.gg/huvWHBq) great platform for troubleshooting and socialising. 

* RepRap [Forums](https://reprap.org/forum/)