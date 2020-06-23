This page is incomplete. You can help by expanding upon it.|
:--:|
If you've not contributed to this wiki before, some guidance and help can be found on this page: [How to contribute to this wiki](http://www.reddit.com/r/3DPrinting/wiki/HowToContribute).|

*****


##FOOD SAFETY?

3d prints aren't food safe (even if the materials used to make them are), this is due to the layering process these machines use. It makes thousands of tiny grooves, which are [just perfect for growing mould in](https://www.reddit.com/r/3dprinting/comments/bogjhp/_/).


There's an awful lot of science that goes into making an item food safe.  [Here](https://www.reddit.com/r/3Dprinting/comments/9ue5ew/dyeing_sla_clear_resin_enhanced_the_aesthetic/e93pv00/)'s an expert discussing the issue.

Food safety is tricky. You're not getting anything FDA approved off of a 3D printer.
Actual safety is a bit trickier. Keep in mind that anything on this wiki is conjecture and that the editors are by no means experts on the matter.

ABS plastic is generally food safe, but there are lots of additives to it that aren't. There's no real way to verify that any given filament manufacturer hasn't added something dangerous, but the worst you're probably going to get would be similarly dangerous to BPA or a mild carcinogen. If you purchase from a good supplies, odds are pretty good it's pure ABS.

PLA is generally food safe and much less likely to have weird additives. Sadly you can't use acetone vapour smoothing, and it's thus less tenable.

The problem is that hobbyist (FFF) 3D printers create a rough semi-porous surface. Bacteria can live in those holes. If you're using an FFF printer you need to run it through an acetone vapour chamber to seal up those holes. This presumably would result in a more appropriate surface finish, but rigorous testing on this has not been performed. If nothing else, the parts could be washed more easily after this treatment.

As for services like Shapeways or i.materialise, they mostly use SLS based printers. They don't tell you what their plastic actually is, and it's unknown how safe their surface finish is.
Shapeways offers glazed ceramics that they say is food safe.

PET/PETG is another good option if you are looking for a safe material, keep in mind though that you will still want to seal this after you print it to avoid bacteria growth.


##CAN YOU HELP ME 3D PRINT A GUN OR OTHER WEAPON? IF NOT, CAN YOU PROVIDE ME INFORMATION ON DOING SO?

No.

Contact a licensed gunsmith and/or your local law enforcement. 3D printers are not good at making weaponsbut they are good at making other things. The crux of the issue regarding weapons is that the members of /r/3DPrinting are not qualified to navigate the legal maze that is international arms trade law. Also, our printers may make things a little bit differently than yours does, and the laws in our area may not be quite the same as yours. Advice that is legal for us and works safely for us could be illegal and/or dangerous for someone else, and there is no way for us to know without checking in person. As such, we recommend that you find qualified local sources of both legal and technical advice to ensure that you aren't breaking any local laws and anything you make is safe.

Note that if you are in New South Wales, Australia, it is an offense to even download and possess the STL or CAD files for a 3D-printed or milled gun under Section 51F of the Firearms Act 1996 (maximum 14 years imprisonment).

TL;DR: In general, if you feel like you need to ask for help with or advice about printing a gun on the internet you probably should not be printing a gun. However, if you printed a gun, it's OK to post some pictures on the internet to show off.


##Transparent Parts

The easiest way to print transparent parts is with [resin printing](http://www.reddit.com/r/3DPrinting/wiki/ResinPrinting), however it's also [achievable with FDM](http://fenneclabs.net/index.php/2018/12/09/3d-printing-transparent-parts-using-fdm-fff-printer/)


##Fabric Printing 

A guide to incorporating fabric into your prints can be found [here](https://letsprint3d.net/2019/01/26/guide-3d-printing-onto-fabric/)

## Non-planar Printing 
Layer stepping can be smoothed using [this technique](https://www.reddit.com/r/3Dprinting/comments/czephq/has_anyone_tried_nonplanar_printing/)

## Reducing support material
Can be done by altering the model to contain a [thin bridge](https://www.reddit.com/r/3Dprinting/comments/cxqjhu/very_useful_printing_technique_i_came_across_on/)

##3D Printing as a business 

Spreadsheet doc /u/crua9 made [this tool](https://docs.google.com/spreadsheets/d/18JOrq52kxPv3MfG0jrhy1fCkAC4ac8jtW6kIEN65_Yw/edit?usp=sharing). The sheet is filled with junk info, but you can copy it to your own Google account. The tool will help you keep track of the filament you use, how much you have, what you're buying, and several other things. Please feel free to message /u/crua9 if you have questions about the tool.

##Lithophane (3D printed pictures)
This method lets you make a simple 3D print of most 2D pictures. Once you shine a light through the print, you can see the picture. There are plenty of [free online tools](http://3dp.rocks/lithophane/) that you can use.

##Possible way to save a print that stopped mid-way

This [video guide](https://youtu.be/-hC1FylcvZ0) was made by /u/crua9. Within the description of the video there is links to help you navigate your gcode. In a nutshell the guide gets into editing the gcode you're using to print from where the machine stopped printing. Note that you will still need to find what caused the problem, and you need to solve it. But at at least you don't have to start completely over with this.

Also note that this guide can only help you if the area that it stopped printing was clean or might have a little fuzz. This is to include you being able to clean a level without removing the print from the bed. Also note that this guide is only for FDM printers. For any other type of printer, it is best to use your own judgment if this will apply.