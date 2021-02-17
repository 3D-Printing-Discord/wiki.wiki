[[Home]] > [[Guides]] > [[Special Techniques and Goals]]

An intro is needed.

## Food Safety

3d prints aren't food safe (even if the [materials](https://github.com/3DprinterDiscord/wiki/wiki/Materials) used to make them are), this is due to the layering process these machines use. It makes thousands of tiny grooves, which are [just perfect for growing mould in](https://www.reddit.com/r/3dprinting/comments/bogjhp/_/).


There's an awful lot of science that goes into making an item food safe.  [Here](https://www.reddit.com/r/3Dprinting/comments/9ue5ew/dyeing_sla_clear_resin_enhanced_the_aesthetic/e93pv00/)'s an expert discussing the issue.

Food safety is tricky. You're not getting anything FDA approved off of a 3D printer.
Actual safety is a bit trickier. Keep in mind that anything on this page is conjecture and that the editors are by no means experts on the matter.

[ABS](https://github.com/3DprinterDiscord/wiki/wiki/Materials#ffffdm) plastic is generally food safe, but there are lots of additives to it that aren't. There's no real way to verify that any given filament manufacturer hasn't added something dangerous, but the worst you're probably going to get would be similarly dangerous to BPA or a mild carcinogen. If you purchase from a good supplies, odds are pretty good it's pure ABS.

[PLA](https://github.com/3DprinterDiscord/wiki/wiki/Materials#ffffdm) is generally food safe and much less likely to have weird additives. Sadly you can't use acetone vapour smoothing, and it's thus less tenable.

The problem is that hobbyist ([FFF](https://github.com/3DprinterDiscord/wiki/wiki/Types-of-Printing#fff)) 3D printers create a rough semi-porous surface. Bacteria can live in those holes. If you're using an FFF printer you need to run it through an acetone vapour chamber to seal up those holes. This presumably would result in a more appropriate surface finish, but rigorous testing on this has not been performed. If nothing else, the parts could be washed more easily after this treatment.

As for [services](https://github.com/3DprinterDiscord/wiki/wiki/Printing,-Model-Hosting-and-Design-Services) like Shapeways or i.materialise, they mostly use SLS based printers. They don't tell you what their plastic actually is, and it's unknown how safe their surface finish is.
Shapeways offers glazed ceramics that they say is food safe.

[PET/PETG](https://github.com/3DprinterDiscord/wiki/wiki/Materials#ffffdm) is another good option if you are looking for a safe material, keep in mind though that you will still want to seal this after you print it to avoid bacteria growth.



## Transparent Parts

The easiest way to print transparent parts is with [resin printing](https://github.com/3DprinterDiscord/wiki/wiki/Resin), however it's also [achievable with FFF](http://fenneclabs.net/index.php/2018/12/09/3d-printing-transparent-parts-using-fdm-fff-printer/)

## Fabric Printing 

A guide to incorporating fabric into your prints can be found [here](https://letsprint3d.net/2019/01/26/guide-3d-printing-onto-fabric/)

## Non Planar Printing 
Layer stepping can be smoothed using [this technique(https://www.reddit.com/r/3Dprinting/comments/czephq/has_anyone_tried_nonplanar_printing/)
Also see the [Non Planar Printing](https://github.com/3DprinterDiscord/wiki/wiki/Non-Planar-Printing) page on this wiki.

## Reducing support material
Can be done by altering the model to contain a [thin bridge](https://www.reddit.com/r/3Dprinting/comments/cxqjhu/very_useful_printing_technique_i_came_across_on/)

## 3D Printing as a business 

Spreadsheet doc /u/crua9 made [this tool](https://docs.google.com/spreadsheets/d/18JOrq52kxPv3MfG0jrhy1fCkAC4ac8jtW6kIEN65_Yw/edit?usp=sharing). The sheet is filled with junk info, but you can copy it to your own Google account. The tool will help you keep track of the filament you use, how much you have, what you're buying, and several other things. Please feel free to message /u/crua9 if you have questions about the tool.

## Lithophane (3D printed pictures)
This method lets you make a simple 3D print of most 2D pictures. Once you shine a light through the print, you can see the picture. There are plenty of [free online tools](http://3dp.rocks/lithophane/) that you can use.

## Possible way to save a print that stopped mid-way

This [video guide](https://youtu.be/-hC1FylcvZ0) was made by /u/crua9. Within the description of the video there is links to help you navigate your gcode. In a nutshell the guide gets into editing the gcode you're using to print from where the machine stopped printing. Note that you will still need to find what caused the problem, and you need to solve it. But at at least you don't have to start completely over with this.

Also note that this guide can only help you if the area that it stopped printing was clean or might have a little fuzz. This is to include you being able to clean a level without removing the print from the bed. Also note that this guide is only for FDM printers. For any other type of printer, it is best to use your own judgment if this will apply.