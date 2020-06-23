This page is incomplete. You can help by expanding upon it.|
:--:|
If you've not contributed to this wiki before, some guidance and help can be found on this page: [How to contribute to this wiki](http://www.reddit.com/r/3DPrinting/wiki/HowToContribute).|

*****

* [how to install a glass bed](https://letsprint3d.net/2017/07/21/guide-how-to-install-glass-bed/)
* [critical safety upgrades for an Anet A8](https://letsprint3d.net/2018/05/30/critical-safety-mods-upgrade-anet-a8/)
* [flash bootloader to a Melzi board](https://letsprint3d.net/2018/07/22/guide-how-to-flash-a-bootloader-on-melzi-boards/)
* [make a filament drier](https://letsprint3d.net/2018/04/20/how-to-make-a-filament-dryer/)
* [How to Easily Add Any Types of LEDs to Your 3d Printer](https://www.instructables.com/id/How-to-Easily-Add-Any-Types-of-LEDs-to-Your-3d-Pri/)



#Hotends
A great overview of hotends can be found in this [video](https://www.youtube.com/watch?v=OzRAVkXjw3I) the information therein is key to understanding how hotends get clogged, and how to prevent that happening. 

A wonderfully comprehensive guide to all metal hotends can be found [here](https://letsprint3d.net/2019/08/25/all-metal-hotends-troubleshooting-guide/).



***note: this section is very old and needs to include discussion of Slice Engineering, new offerings from J-Head/Hotends.com such as the Hi-Flow, which clones of E3D products are acceptable, the E3D Volcano/Supervolcano, and more.***


*Italicized* denotes non-official data source

|        Manufacturer        |      Make     |  Model  | Sensor Option | Filament Diameter | Bowden Available? | Max Temp °C) | PTFE Components |         Mount        | Assembled? | Nozzle Min (mm) | Nozzle Max (mm) | Replaceable Nozzle? | Hardened Nozzles? |     Cooling?    |
|:--------------------------:|:-------------:|:-------:|:-------------:|:-----------------:|:-----------------:|:--------------:|:---------------:|:--------------------:|:----------:|:---------------:|:---------------:|:-------------------:|:-----------------:|:---------------:|
|             E3D            |       V6      |    V6   |   Thermistor  |  1.75mm / 3.00mm  |        Yes        |       295      |       Yes       |   E3D Groove Mount   |  Available |       0.25      |       0.80      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |       V6      |    V6   |  Thermocouple |  1.75mm / 3.00mm  |        Yes        |       420      |       Yes       |   E3D Groove Mount   |     No     |       0.25      |       0.80      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |       V6      |   Lite  |   Thermistor  |    1.75mm Only    |        Yes        |       245      |       Yes       |   E3D Groove Mount   |     No     |       0.25      |       0.80      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |       V6      | Volcano |   Thermistor  |  1.75mm / 3.00mm  |        Yes        |       295      |       Yes       |   E3D Groove Mount   |     No     |       0.40      |       1.20      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |       V6      | Volcano |  Thermocouple |  1.75mm / 3.00mm  |        Yes        |       420      |       Yes       |   E3D Groove Mount   |     No     |       0.40      |       1.20      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |    Chimera    |    V6   |   Thermistor  |    1.75mm Only    |        Yes        |       295      |       Yes       |  Custom Bolt Pattern |     No     |       0.25      |       0.80      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |    Chimera    |    V6   |  Thermocouple |    1.75mm Only    |        Yes        |       420      |       Yes       |  Custom Bolt Pattern |     No     |       0.25      |       0.80      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |    Chimera    | Volcano |   Thermistor  |    1.75mm Only    |        Yes        |       295      |       Yes       |  Custom Bolt Pattern |     No     |       0.40      |       1.20      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |    Chimera    | Volcano |  Thermocouple |    1.75mm Only    |        Yes        |       420      |       Yes       |  Custom Bolt Pattern |     No     |       0.40      |       1.20      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |    Cyclops    |    V6   |   Thermistor  |    1.75mm Only    |        Yes        |       295      |       Yes       |  Custom Bolt Pattern |     No     |       0.25      |       0.80      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |    Cyclops    |    V6   |  Thermocouple |    1.75mm Only    |        Yes        |       420      |       Yes       |  Custom Bolt Pattern |     No     |       0.25      |       0.80      |         Yes         |  Stainless Steel  |  Fan Recomended |
|             E3D            |     Kraken    |    V6   |   Thermistor  |    1.75mm Only    |    Bowden Only    |       295      |        No       |  Custom Bolt Pattern |     No     |       0.25      |       0.80      |         Yes         |  Stainless Steel  |   Water Cooled  |
|             E3D            |     Kraken    |    V6   |  Thermocouple |    1.75mm Only    |    Bowden Only    |       420      |        No       |  Custom Bolt Pattern |     No     |       0.25      |       0.80      |         Yes         |  Stainless Steel  |   Water Cooled  |
|             E3D            |     Kraken    | Volcano |   Thermistor  |    1.75mm Only    |    Bowden Only    |       295      |        No       |  Custom Bolt Pattern |     No     |       0.40      |       1.20      |         Yes         |  Stainless Steel  |   Water Cooled  |
|             E3D            |     Kraken    | Volcano |  Thermocouple |    1.75mm Only    |    Bowden Only    |       420      |        No       |  Custom Bolt Pattern |     No     |       0.40      |       1.20      |         Yes         |  Stainless Steel  |   Water Cooled  |
|       RepRapDiscount       |    Hexagon    | Hexagon |   Thermistor  |  1.75mm / 3.00mm  |        Yes        |       300      |        No       | Standard Groovemount |     No     |       0.30      |       0.50      |         Yes         |   E3D SS Nozzles  | Fan Recommended |
| Reifsnyder Precision Works |     J-head    | Mk V-BV |   Thermistor  |  1.75mm / 3.00mm  |        Yes        |       247      |       Yes       | Standard Groovemount |     Yes    |       0.35      |       0.50      |  Heater Block Swap  |         No        |   Fan Helpful   |
|        Aleph Objects       |    Hexagon    |    v2   |   Thermistor  |     3.00 Only     |        Yes        |       300      |        No       | Standard Groovemount |     Yes    |       0.35      |       0.50      |         Yes         |   E3D SS Nozzles  | Fan Recommended |
|        Aleph Objects       | Budaschnozzle |   2.0   |   Thermistor  |  1.75mm / 3.00mm  |        Yes        |     240    |   PEEK |  Custom Bolt Pattern |     Yes    |       0.25      |       0.75      |         Yes         |         No        | Fan Recommended |
|          Printrbot         |      Ubis     |   13S   |   Thermistor  |    1.75mm Only    |         No        |       270      |       PEEK      | Standard Groovemount |     No     |       0.20      |       1.00      |         Yes         |   E3D SS Nozzles  |    Not Needed   |
|          Printrbot         |      Ubis     | Ceramic |   Thermistor  |    1.75mm Only    |         No        |      *240?*      |     *PEEK?*      | Standard Groovemount |     Yes    |       0.20      |       1.00      |         Yes         |   E3D SS Nozzles  | Fan recommended |
|       B3 Innovations       |      Pico     |   Pico  |  Thermistor 1 |  1.75mm / 3.00mm  |        Yes        |       300      |        No       |    Groove or Bolt    |     No     |       0.30      |       0.60      |         Yes         |  Stainless Steel  | Fan recommended |
|       B3 Innovations       |      Pico     |   Pico  |  Thermistor 2 |  1.75mm / 3.00mm  |        Yes        |       500      |        No       |    Groove or Bolt    |     No     |       0.30      |       0.60      |         Yes         |  Stainless Steel  | Fan recommended |
|     DisTech Automation     |   Prometheus  |    V2   |   Thermistor  |  1.75mm / 3.00mm  |        Yes        |       300      |       Yes       | Standard Groovemount |     No     |       0.30      |       1.00      |         Yes         |  Stainless Steel  | Fan recommended |

* **[DeltaPrintr Mini](https://www.deltaprintr.com/product/mini-hotend/):** As the name implies, this hotend was designed from the ground up to be best suited to delta printer designs, though it is not limited only to such designs. An incredibly light, small hotend, it is well suited for any weight sensitive application. One of the quickest to heat designs, and capable of printing at up to 270C, the hotend sits right in the middle of typical temperature ranges. Fastens to the printer with two M3 screws, rather than the more typical groovemount used on other hotends.

* **[DyzEND-X](https://dyzedesign.com/shop/hotends/dyzend-x-hotend-1-75mm/):** Rated to sustained print temperatures of 500C, with an all stainless steel and titanium construction, the DyzEND-X is a durable hotend designed for abrasive and/or difficult to print with materials. Due to its construction, it is somewhat heavier than other hotends, and may take somewhat longer to heat up. 

* **[E3D V6](https://e3d-online.com/v6-all-metal-hotend):** Rated to 300C with included thermistor or 450C with optional thermocouple. Whole ecosystem of add-ons and upgrades.  Be sure to get an original E3D, clones may look nearly identical to the real thing, but are all but certain to be vastly inferior. The E3D features a modular design overall, with variants on the heat sink or heat block available to easily convert existing equipment to dual, or even quad-extrusion systems all in one integrated part. Also available is the Volcano attachment, which makes for a significantly longer heat chamber and can in some cases rapidly increase print speeds with its larger diameter nozzle orifice. Newer models have a silicone boot to keep the heat block and nozzle clean, as well as ensure temperature stability.  The E3D v6 features a user-replaceable heat break that allows this part to be easily replaced in the event of damage, and also allowing further innovation using the E3D cold-end (see the Diamond Hotend).

* **[E3D Lite6](https://e3d-online.com/lite6-hotend):** Using a simplified design with a PTFE liner and a steel heatsink instead of an aluminum one, the E3D Lite6 is a low cost entry-level variant of the v6. Its design limits it to temperatures under 245C (as opposed to the 300-500C possible with the typical E3Dv6), it still functions well to print PLA, ABS, and other lower temperature materials. Also compatible with other E3D components, which means with only a few new parts the Lite can be upgraded to the full v6. The Lite6 heatsink and its heat break are a single unit, which means in the event of deformation, this unit must be replaced entirely.

* **[E3D Chimera+/Cyclops+](https://e3d-online.com/hotends/multi-extrusion)** Dual extrusion with a single cooler body and either a combined heater block and a single nozzle or separate heater blocks and nozzles. The normal version is air cooled, but a water cooled cooling block is available

* **[E3D Titan areo hotend](https://e3d-online.com/titan-aero)** All-in-one hotend and extruder. This provides a compact package which can be used to make a lightweight direct extruder carriage. A water cooled version, the [Titan Aqua](https://e3d-online.com/titan-aqua) also exists.

* **[E3D Hemera hotend](https://e3d-online.com/blog/2019/11/29/e3d-hemera-a-next-generation-extrusion-system/)** This is an all-in-one hotend and extruder with a very short filament path enabling it to print flexible filaments fast ~50mm/s. This is only currently compatible with 1.75mm filament and comes in both direct drive or bowden kits if you just want to take advantage of the dual drive gears and filament constraining abilities.  

* **Hexagon:** Well respected all-metal hotend capable of reaching temperatures up to 300C. A silicone boot is included with newer Hexagon kits to avoid needing adhesives to secure any parts, and ensure temperature stability when a cooling fan is active.

* **Hexagon AO:** Similar to the Hexagon, the Hexagon AO is a custom hot end co-designed by RepRapDiscount and Aleph Objects. It features a longer heat block, shorter cooling area, thermistor retention plate and ground screw lug. Used primarily on the Lulzbot line of printers by Aleph Objects.

* **[Genuine J-head](https://hotends.com/shop/product/genuine-j-headtm-10-15):** Once the most popular hot end, production of this hot end has been stopped by its creator.  Not all J-head hot ends are created equal - most products claiming to be "J-heads" now are clones, and universally considered inferior to a proper J-head. While reliable, the J-head can be seen as somewhat antiquated, due to its non-removable nozzle and average temperature range. A J-head is still a respectable, durable part, however, and if it is certified as genuine is still a viable option.

* **[Genuine J-head HiFlow](https://hotends.com/shop/product/j-headtm-12-hiflow-23):** A J-Head made out of metal which is able to achieve higher flow rates.

* **Pico:** The Pico features all-stainless steel construction with a vertical heater cartridge, fiberglass covered connectors and is mostly a single piece (unlike the e3d and Hexagons which come in several parts that must be assembled). The Pico includes options for 300C or 500C operation when ordering.

* **[DisTech Prometheus V2](https://www.distechautomation.com/products/prometheus-v2):** The Prometheus is unique in that it was built to be as configurable as possible. The design of the hotend can be modified in many ways to facilitate working with specific materials. Because of this, the Prometheus design diverges in a few ways from typical hotend design. Its biggest difference comes in its nozzle design. Unlike most hotends, the nozzle and melting area of the Prometheus are a single, continuous unit. Also unlike typical hotends, the bodies of the nozzles grow longer as the diameter becomes wider, which allows for higher flow rate, and further customization.

* **[Ubis](https://ubishotends.com/):** Printrbot's line of hot ends. Available in both all-metal and PEEK variants, the Ubis hot ends are something of a self sustained ecosystem, used rarely outside of Printrbot machines. Several deviations from "typical" hot end designs exist, such as a ring shaped heating element as opposed to the more standard cartridge based systems, and completely different nozzle designs.

* **[RepRap.me Diamond](https://reprap.me/extruder/diamond-hotend.html):** The Diamond hot end is an innovative design for multi-color printing.  Three E3D cold ends provide filament to a single hot-end, allowing colors to be selected during a print without using additional print tools. In order to use this hotend, you'll need a printer with 3 drivers for extruders.

* **[Slice Engineering Mosquito](https://www.sliceengineering.com/shop/the-mosquito-hotend):** Slice Engineering makes a high end hotend which can achieve high flow rates in a small package. Its design also allows for changing nozzles without running the risk of unseating the heat break from the cooling body.

* **Clones:** These are very hit or miss, mostly miss. There are many clones available from various sources that often do not meet the quality or reliability of original equipment.  Some hot end producers offer assistance in finding original equipment resellers, such as e3d's [Genuine Check Page](http://e3d-online.com/Genuine-Check), which allows one to check if a seller is certified by the company to be carrying their products. Otherwise, there is no real guarantee of the components working upon arrival, and support from the company will be sparse if problems arise.


#Dampener Feet
Can help reduce vibration artifacts. A good set can be found [here](https://www.thingiverse.com/thing:3496474)

#Upgrades
Upgrading your printer can be a very daunting task and can be quite difficult to navigate through the many different options you have for upgrades. I have collated the most popular upgrades from across Model Host Services such as [Thingiverse](https://www.thingiverse.com/) and the most popular and frequently recommended upgrades in the r/3DPrinting subreddit.
This is a guide that will give you ideas as to what upgrades or modifications you may want to make to your printer. I will continually be adding to and updating this list, I would love other members of the community to contribute to this as well :).

##Cooling
|Upgrades/Mods|Benefits|Suitable Machines|Resources|
|:--|:---|:---|:---|
|Hero Me Fan Duct|More uniform part cooling and allows you to install more or quieter print fans.|CR-10/S/Pro **,** Ender3/Pro/5|[CR-10/S Ender3/Pro/5 with Original Hotend](https://www.thingiverse.com/thing:3182917) **,** [CR-10S Pro](https://www.thingiverse.com/thing:3433619) **,** [CR-10 Ender 3/Pro/5 with E3D V6 Hotend](https://www.thingiverse.com/thing:3370065) **,** [Installing and Testing the Hero Me Fan Duct](https://www.youtube.com/watch?v=xPvLKSClShc)| 
|Petsfang Bullseye Fan Duct|More uniform part cooling and allows you to install more or quieter print fans.|Tevo Tornado **,** CR-10/S4/S5 **,** Ender 2/3|[Thingiverse Link](https://www.thingiverse.com/thing:2759439) **,** [Installing and testing the Petsfang Bullseye Duct](https://www.youtube.com/watch?v=xmZCwJDyxYU)|
##Cable Management and Frame mods
|Upgrades/Mods|Benefits|Suitable Machines|Resources|
|:--|:---|:---|:---|
|Cable Chain|Reduces strain on print bed and hot end cables. Reduces chance of the cables catching on something.|Ender 3 **,** CR-10 **,** Prusa MK2/S|[Ender 3](https://www.thingiverse.com/thing:2920060) **,** [CR-10 X axis](https://www.thingiverse.com/thing:2923095) **,** [CR-10 Z axis](https://www.thingiverse.com/thing:2757810) **,** [CR-10 Y axis](https://www.thingiverse.com/thing:2757810) **,** [Prusa MK2](https://www.thingiverse.com/thing:1725591) **,** [Prusa MK2S](https://www.thingiverse.com/thing:2311596)|
|Z-axis Stepper Cable Clip - Ender 3|Stops the X stepper and hotend cables from getting caught by the print bed. Minimal effect on the maximum print height.|Ender 3|[Thingiverse Link](https://www.thingiverse.com/thing:2949858)|
|Display Ribbon Cable Clip - Ender 3|Tidier routing of the display cable, eliminates possibility from getting caught on bed adjustment knobs. |Ender 3|[Thingiverse Link](https://www.thingiverse.com/thing:2880021)|
|Bear Upgrade for Prusa i3|It is a more rigid and reliable solution compared to the stock frame, also allows more customisation. |Prusa i3 MK2(S), MK2.5(S) and MK3(S)|[Thingiverse Link](https://www.thingiverse.com/thing:2808408)|
|Frame Braces|Increases rigidity of frame to combat vibration and shifting issues.|CR-10 **,** Tevo Tornado **,** Afinibot|[Thingiverse Link](https://www.thingiverse.com/thing:2123233)|
##Spool Holder and Filament Guide
|Upgrades/Mods|Benefits|Suitable Machines|Resources|
|:--|:---|:---|:---|
|Free-standing Spool Holder|Ease of changing filament, especially with different sized spools and having the ability to have multiple holders so that multiple spools can be ready to go. There are many options, the ones linked are the most popular. Please edit if there are better ones out there.|This should work with virtually any FFF printer as long as the filament can be fed from an external spool holder.|[PHIL - Fully Printed Spool Holder](https://www.thingiverse.com/thing:996398) **,** [The Ultimate Spool Holder (TUSH) - requires 608 bearings](https://www.thingiverse.com/thing:2047554) **,** [Adjustable Spool Holder](https://www.thingiverse.com/thing:4105234)|
|Filament Guide|Creates a better path for the filament to go on to reduce resistance and filament binding.|Ender 3/Pro **,** Monoprice Select Mini|[Ender 3/Pro](https://www.thingiverse.com/thing:2917932) **,** [Monoprice Select Mini](https://www.thingiverse.com/thing:2163508)|
##Printer and Electronics Enclosures
|Upgrades/Mods|Benefits|Suitable Machines|Resources|
|:--|:---|:---|:---|
|Printer Enclosure ([LACK](https://www.ikea.com/au/en/catalog/products/70352937/))|Very cheap enclosure solution. Gives the ability to increase the ambient temperature around the printer to print materials such as ABS and Nylon. Discourages unwanted hands on the printer.|Ender 3 **,** Prusa MK3/S As well as possibly any printer that can fit inside the Lack Enclosure|[Ender 3](https://www.thingiverse.com/thing:3052378) **,** [Prusa MK3/S (No MMU)](https://blog.prusaprinters.org/cheap-simple-3d-printer-enclosure/) **,** [Prusa with MMU2S](https://blog.prusaprinters.org/mmu2s-printer-enclosure/)|
|Rear Mounted Electronics Case - Ender 3|Neat way to house the standard mainboard or the MKS Gen L or SKR 1.3. Also has room for a Raspberry Pi, fan, buck converter and two relays on the other side.|Ender 3|[Thingiverse Link](https://www.thingiverse.com/thing:3688967) **,** [Installation Guide](https://youtu.be/k83M5H796U8)|
##Recommended Modifications
|Upgrades/Mods|Benefits|Suitable Machines|Resources|
|:--|:---|:---|:---|
|Fan Shroud Cover - Ender 3|Stops stray bits of plastic falling into the fan and electronics case.|Only an issue on the standard Ender 3|[Thingiverse Link](https://www.thingiverse.com/thing:2935204)|
|Belt Tensioner|Makes it easier to adjust the tension of the Y and X axis belts than the stock method.|Ender 3 **,** Anet A6/A8 **,** CR-10|[Ender 3](https://www.thingiverse.com/thing:2986144) **,** [Anet A6/A8](https://www.thingiverse.com/thing:1959208) **,** [CR-10 X Axis](https://www.thingiverse.com/thing:2233139) **,** [CR-10 Y Axis](https://www.thingiverse.com/thing:2168903)|
|Z-motor Spacer|Supports Z-motor and aligns it to stop the lead screw from binding.|Ender 3|[Thingiverse Link](https://www.thingiverse.com/thing:2925230/)|
|Extended Extruder Arm|Creates more leverage to easily open the extruder arm.|CR-10/S4/S5 **,** Ender 2/3/Pro/4/5|[Thingiverse Link](https://www.thingiverse.com/thing:2492903)|
|Anti-vibration Feet|Isolates and eliminate vibrations as well as reduce noise.|Prusa MK3S|[Thingiverse Link](https://www.thingiverse.com/thing:3496474)|
|Extruder Gear Knob|Makes it easier to unload, load and purge filament.|Anycubic I3 Mega **,** Ender 3/Pro **,** CR-10|[Anycubic I3 Mega](https://www.thingiverse.com/thing:2747964) **,** [Ender 3/Pro, CR-10](https://www.thingiverse.com/thing:3176144)|
|Bowden Coupler Pressure Fix|Fixes an issue where the PTFE tube pops out of the Bowden Coupler.|Ender 3. This should also work on any bowden style machine with the same or similar coupler.|[Thingiverse Link](https://www.thingiverse.com/thing:2994683)|
|Z-axis Adjustment Knob|Makes it easier to move the x axis gantry up and down when stepper motors are disabled.|Ender 3 **,** CR-10 Mini **,** Hictop **,** Tevo Tornado|[Thingiverse Link](https://www.thingiverse.com/thing:2534990)|
##Camera Mounts 
|Upgrades/Mods|Benefits|Suitable Machines|Resources|
|:--|:---|:---|:---|
|T-Slot, V-Slot Camera Mount|Used to mount a web or action camera for recording prints and time lapses. See Thingiverse link for currently supported cameras.|CR-10 **,** Tevo Tornado **,** Ender 3 **,** Prusa MK3/S|[Thingiverse Link](https://www.thingiverse.com/thing:2477180)|
##Useful or Aesthetic Mods
|Upgrades/Mods|Benefits|Suitable Machines|Resources|
|:--|:---|:---|:---|
|Printer Drawers/Trays|Adds storage to printers, saving space and reducing clutter.|Prusa MK3/S  **,** Ender 3|[Prusa MK3/S drawers](https://www.thingiverse.com/thing:3124672) **,** [Prusa MK3/S trays](https://www.prusaprinters.org/prints/974-prusa-mk3-sideboxes-for-some-tools) **,** [Ender 3 Tray](https://www.thingiverse.com/thing:2957317) **,** [Ender 3 Drawer](https://www.thingiverse.com/thing:2989218)|
|Tool Holder|Puts all commonly used tools within easy reach of the printer and reduces clutter.|Anet A8 **,** Ender 3 **,** CR-10|[Anet A8](https://www.thingiverse.com/thing:2072360) **,** [Ender 3 and CR-10](https://www.thingiverse.com/thing:2886395)|
|LCD Screen Cover|Stops the printer from being a beacon of light while printing overnight.|Prusa MK2/S , MK3/S **,** Ender 3/Pro|[Ender 3/Pro](https://www.thingiverse.com/thing:3685571) **,** [Prusa MK2/S &amp; MK3/S](https://www.thingiverse.com/thing:3357188)  Recommended to print in an opaque material|
|Ender 3 EndCap| Add some bling to your printer with endcaps for the extrusions|Ender 3|[Thingiverse Link](https://www.thingiverse.com/thing:2914343)|