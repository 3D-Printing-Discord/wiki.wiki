[[Home]] > [[Materials]]

This article relates to different material types used in 3D printing, their properties and common applications.

*****

 ****Table of Contents****

[Materials](https://github.com/3DprinterDiscord/wiki/wiki/Materials) 
* [Filaments](https://github.com/3DprinterDiscord/wiki/wiki/Materials#filaments)  
  * [FFF/FDM](https://github.com/3DprinterDiscord/wiki/wiki/Materials#ffffdm)
    * [Filament Colours](https://github.com/3DprinterDiscord/wiki/wiki/Materials#filament-colours)
* [SLS](https://github.com/3DprinterDiscord/wiki/wiki/Materials#sls) 
* [Other Exotic Materials](https://github.com/3DprinterDiscord/wiki/wiki/Materials#other-exotic-materials)
* [Safety](https://github.com/3DprinterDiscord/wiki/wiki/Materials#safety) 
  * [Filament Safety](https://github.com/3DprinterDiscord/wiki/wiki/Materials#filament-safety) 
* [Filament Care](https://github.com/3DprinterDiscord/wiki/wiki/Materials#filament-care) 

*****
 
## Filaments

 We have a filament chart [here](https://github.com/3DprinterDiscord/wiki/wiki/Filaments)

[Filament map](https://filamentmap.ion.nu/)
 
### FFF/FDM
 
* [Ultimaker Guide to Materials](https://ultimaker.com/en/resources/50296-which-material-should-i-use)

* [PETG](https://letsprint3d.net/2017/08/08/how-to-print-petg)
 
Many types of plastics are available for printing with [FFF/FDM](https://github.com/3DprinterDiscord/wiki/wiki/Types-of-Printing#fff) machines. The most popular and affordable (&lt;$25/kg) are PLA, ABS, and PET-G.
 
* **PLA** (Polylactic Acid) is a bioplastic which is supposedly able to decompose in industrial composters, which makes it somewhat more environmentally friendly than others. It is known as a very easy plastic to print as it has one of the lowest levels of "thermal shrink", causing it to have less warping and curling as it cools down. It can even be printed without a heated bed. Strength-wise it does well, especially if it [is annealed](https://www.youtube.com/watch?v=CZX8eHC7fws). It is very rigid and its typical failure mode is relatively sudden breaking. PLA is also not very temperature-tolerant in its unannealed state and as such is unsuitable for prints which may be exposed to the hot interior of a car in summer, for example.

PLA is often considered the easiest to print material, and as such is great choice for beginners. It has very low temperature requirements (generally 190-220c), and does not require an enclosure. PLA ideally should have a relatively high amount of part cooling for the best quality prints. Insufficient part cooling may result in bad overhangs, bridges, and bad surface quality.
 
* **ABS** (Acrylonitrile butadiene styrene) is a very common engineering plastic which has been adapted for 3D printing. It requires ventilation of the room it is printed in due to its unpleasant fume emissions while printing. It is also known for warping if printed outside a stable temperature enclosure. ABS is printed at higher temperatures that are near the threshold of not being printable with PTFE-lined hot ends, and requires very hot heated bed temperatures 90C). That being said, it has a less abrupt failure mode than PLA, is more temperature tolerant, and is stronger by some measures. Finally, you can use acetone to both [vapour smooth](http://blog.reprap.org/2013/02/vapor-treating-abs-rp-parts.html) and weld ABS parts together.
 
* **PET-G** (Polyethylene Terephthalate Glycol) is the most popular copolyester for 3D-printing and consists of PET known from plastic bottles + glycole. The addition of glycole increases printability but worsens mechanical/thermal properties. PET-G usually is more flexible than PLA and ABS and can withstand heat up to ~75°C which lies right in between. Further properties are a good chemical resistance, high translucency, a shiny surface and very good layer adhesion. PET-G is available for print temperatures of 210-260°C and requires a heated bed of ~70°C. Part cooling fan can be used but strongly affects layer adhesion in a negative way. One common issue with printing PET-G is it's tendency to string which causes blobs of molten plastic on the nozzle which can get dropped on the print, eventually causing uneven surfaces on the printed part. Countermeasures include increased retraction, a steady print speed, a disabled part cooling fan and slight underextrusion.

* **TPU/TPE** (thermoplastic polyurethane) is the most commonly printed elastomer (rubber-like plastic). It comes in strongly varying hardness grades, while the hardest types can be printed on almost any FDM-printer with a heated bed and the softer types usually require specialized extruders with a straight filament path. Retractions should be kept low (or disabled) and part-cooling fan is supposed to be turned off. Some TPU filaments also require a high-temp hotend able to surpass 250°C.
 
Next, some more specialty and/or more costly materials that provide different properties:
 
* **PC** (Polycarbonate) is known for it's superior translucency, good toughness (similar to PET-G but stronger), great layer adhesion and heat resistance (typically 100-120°C for 3D-printable PC). Basic requirements for printing PC successfully are a hotend able to reach 250-280°C, a print bed at 90-110°C and a bed surface made out of PC (e.g. buildtak) or a glass plate + glue (e.g. magigoo PC). For perfect layer adhesion it's important to disable the part cooling fan and print it in a heated chamber at around 60-90°C.
 
* **Nylon**: Actually polyamide which comes in many different variations (PA6, PA12, PA6/6, etc...). General properties are a very usable balance between stiffness and flexibility, superior layer adhesion and good temperature resistance (~70-180°C). Some types of nylon require specific build plates (phenolic-paper, garolite or compressed wooden boards, etc...) while others print on a glass bed at room temperature. Part fans should always be turned off as it affects layer adhesion and increases warping. Typical hotend temperatures are 250-270°C therefore nylon requires a high-temp hotend. Most nylon grades are very susceptible to humidity and need to be stored dry.

* **PET** (Polyethylene Terephthalate): Non-glycole modified PET is rarer then PET-G but can be printed too. Compared to PET-G, the overall better thermomechanical properties might encourage one to overcome it's difficulties in handling. PET usually requires nozzle-temps of about 260°C and a high and steady flowrate to prevent clogging. It also comes with a slightly higher tendency to shrinking. In most other aspects it requires similar settings like PET-G.

* **PEI** (Polyetherimide): Also known as ULTEM (tm) is rather popular for a print surface material but is also sold as filament. It features heat resistance in a range of ~150-210°C, extraordinary strength and flame-retardancy. Due to it's high demands on equipment (hotend: 330-360°C, bed: 110-160°C, heated chamber: 90-150°C, extremely susceptible to humidity) it's usually only used in professional 3D-printing.

* **PEEK** (Polyether ether ketone): Arguably the most difficult to print and most expensive polymer in this list. Printers able to process this material start from 6000€, while 1kg of PEEK filament sells for about 800€ (to put this in scale: 1kg of pure silver currently is roughly 550€). Technical and financial difficulties aside, it offers outstanding properties when it comes to chemical, mechanical and thermal resistance (~140-240°C) which is why it often is used as a lightweight alternative for metal parts in the automotive- and aerospace industry. When it comes to print-settings, PEEK should be thoroughly dried and printed in an enclosed chamber with a steady flow to prevent premature crystallization. Typical processing temperatures lie in the range of 400-550°C nozzle, and 120-150°C bed/chamber, but it strongly depends on the specific PEEK blend. One easier printable alternative to PEEK is PEKK which displays similar properties.

* **PSU/PPSU** (Polysulfone):

* **PP** (Polypropylene) is the 2nd most produced commodity plastic in the world but is still hardly known as a 3D-printing material. The reason for this most likely is it's tendency to stick only to itself which is why standard print beds don't work with it. After changing the print bed for a PP-sheet or just some PP-tape (e.g. packaging tape) it's pretty straight forward and can be processed on almost every FDM printer. Typical nozzle temps are 220-240°C, a heated bed at 70-80°C is recommended but not obligatory for small parts. Part cooling fan can be used but as it encourages warping, so it should be kept on a moderate speed. Typical properties of PP are elasticity that can compete with TPU filaments, fatigue resistance which make it a popular material for live-hinges and a good chemical resistance.

* **PMMA**: There seems to be no reason for printing PMMA (aka acrylic glass or plexiglass) as it's main selling-point is transparency which can be achieved with much stronger and more temperature resistant materials like PET-G or PC. But it's susceptibility to acetone still gives it's own niche as it can be post-processed in acetone vapor like ABS to create smooth and transparent surfaces. Printing-wise it behaves similar to ABS too.

* **Composites**: A wide range of the polymers above (most commonly: PLA) can also be found as composite materials where the polymer gets mixed with particles to achieve a specific effect to the cost of layer adhesion. Many composites tend to wear your nozzle down much faster than the pure polymer. Next you can find a list of popular fillers:

  * **Wood**: Gives a wooden look and feel
  * **Metal**: Makes it look like metal. Iron fillers can even give magnetic properties to your print. Some metal composites can be finished with various chemicals to give them an artificial patina.
  * **Carbon fiber/Glass fiber**: Enhances stiffness. Carbon fibre can also add strength to parts.
  * **"Glow in the dark"**: Gives the part phosphorescent properties.
* Filaments containing filler materials such as these are usually abrasive, and require either a harder [nozzle](https://github.com/3DprinterDiscord/wiki/wiki/Nozzles) or much more frequent changing of a softer nozzle such as brass.

#### Filament Colours

There are a few places that compare filaments based on their colour:

* [Filament Colour Library](https://filamentcolors.xyz/library/)
* [GreyBeard3D](http://greybeard3d.com/)
 
## SLS
 
[SLS](https://github.com/3DprinterDiscord/wiki/wiki/Types-of-Printing/_edit#sls) granules are used in a wide variety of materials from stainless steel to plastics to silica sand to gypsum. The Irish company Mcor has an SLS-like machine based on shredded paper fiber. Some of these printers can lay down colored materials based on the desired surface coloring patterns described in the model. If you're buying a printer, you're almost definitely buying an FFF printer. SLS printers cost thousands of dollars, compared to FFF printers $400-$2500 range.


## Other Exotic Materials 
 
* Ceramic 
* [Resin](https://github.com/3DprinterDiscord/wiki/wiki/Resin)
* Paste extruder
* Glass
* Food: 
  * Sugar: One of the first hobbyist 3D printers, back in the early days, was the evil mad scientist labs sugar printer. It was a proof of concept--a toy--and was never taken very far. If you want to print something strange like sugar, clay, icing, cement, or anything else you can turn into a paste, then retrofitting any reprap-compatable printer with a paste-extruder like the heated barracuda extruder or the unheated (and cheaper) universal paste extruder is recommended.
  * Chocolate


[Chemical Resistance Chart](https://www.plasticsintl.com/chemical-resistance-chart)

## Safety 
 
### Filament Safety
 
Note: Since this portion of the wiki was written a new joint study has been conducted. Here is a [link to the study](http://pubs.acs.org/doi/pdf/10.1021/acs.est.5b04983) and here is a [link to a brief summary by hack-a-day](http://hackaday.com/2016/02/01/3d-printing-fumes-new-science/).
 
The good news is that their recommendations largely match our previous wiki article, so no major revisions have been undertaken at this time.
 
The most common filament is ABS (citation needed), and a common question is whether it is safe to use indoors. There has never been a study directly linking ABS use to adverse effects, and it is commonly used in a wide range of household products. However, [Acrylonitrile](http://en.wikipedia.org/wiki/Acrylonitrile), [Butadiene](http://en.wikipedia.org/wiki/Butadiene), and [Styrene](http://en.wikipedia.org/wiki/Styrene) are all either classified as carcinogens or mutagens. In other words doing things like breathing them on a regular basis over a long period of time is known to give you cancer or alter your DNA. To be fair, that is true of a lot of other things as well.
 
The thing that in our opinion could make this dangerous is that much like trees; waves at the beach; a pan full of olive oil; or Graphene; 3D printers create small particles called UFPs or ultrafine particles.[^1](http://www.sciencedirect.com/science/article/pii/S1352231013005086), Especially relevant are this passage:
 
One important limitation to this study is that we have no information about the chemical constituents of the UFPs emitted from either type of 3D printer, although condensation of synthetic organic vapors from the thermoplastic feedstocks are likely a large contributor (Morawska et al., 2009). In addition to large differences in emission rates observed between PLA- and ABS-based 3D printers, there may also be differences in toxicity because of differences in chemical composition. As mentioned, thermal decomposition products from ABS have been shown to have toxic effects (Zitting and Savolainen, 1980 and Schaper et al., 1994); however, PLA is known for its biocompatibility and PLA nanoparticles are widely used in drug delivery (Anderson and Shive, 1997 and Hans and Lowman, 2002).
 
And this one:
 
**Conclusions**

In this work, we present some of the first known measurements of which we are aware of UFP emissions from commercially available desktop 3D printers. Emission rates of total UFPs were approximately an order of magnitude higher for 3D printers utilizing an ABS thermoplastic feedstock relative to a PLA feedstock: ~1.9 × 1011 # min-1 compared to ~2.0 × 1010 # min-1. However, both can be characterized as “high emitters” of UFPs. These results suggests caution should be used when operating some commercially available 3D printers in unvented or inadequately filtered indoor environments. Additionally, more controlled experiments should be conducted to more fundamentally evaluate aerosol emissions from a wider range of desktop 3D printers and feedstocks.
 
The primary concern with ultrafine particles is not that they exist, but what they are made of. Any material that the human body is unable to metabolize properly could be dangerous if it becomes an ultrafine particle.
 
Also, it is relevant to note that printing ABS releases HCN (Hydrogen Cyanide) which is neurotoxic in humans when chronic exposure takes place.[^2](http://oehha.ca.gov/air/chronic_rels/pdf/74908.pdf) And:
 
The toxicity of ABS thermal degradation products has been evaluated by five methods ... no apparent toxicological difference exists between the flaming mode and the non-flaming mode.[^3](http://fire.nist.gov/bfrlpubs/fire86/art017.html)
 
And:
 
Acute exposure to lower concentrations (6 to 49 mg/m3) of hydrogen cyanide will cause a variety of effects in humans, such as weakness, headache, nausea, increased rate of respiration, and eye and skin irritation. [link](http://www.epa.gov/ttnatw01/hlthef/cyanide.html)
 
So if you get a headache when you print ABS, immediate changes are needed to ensure the safety of your air supply.
 
Some commercially available home air filters are effective in mitigating UFP and HCN exposure, but they are unlikely to eliminate exposure. [^4](http://www.sciencedirect.com/science/article/pii/S1352231013005086)^,[5](http://portfolio.syracusecoe.org/userfiles/66-107.pdf) 
 
Since carcinogenic exposure appears to be more or less cumulative [^6](http://toxsci.oxfordjournals.org/content/58/1/32.long) we encourage everyone to examine this information and draw their own conclusions, but we highly recommend the use of outside ventilation, or a HEPA, FEF or ESP filter if outside ventilation is unavailable. We have not found any evidence suggesting that PLA is dangerous, though dyes and other additives in PLA filaments could put humans at risk.
 
**TL:DR:**
 
* If you use a 3D printer indoors vent the exhaust outside or get an air purifier.
 
* It may be best to avoid non-biodegradable filaments.
 
* These steps may not be necessary, but the health hazards involved could have severe repercussions for you and those around you decades from now.


## Filament Care 

Some filaments like PLA, Nylon and TPU become waterlogged upon exposure to humidity in the air. This can cause printing defects due to the water boiling as it passes through the extruder, making small popping sounds and giving the printed filament a swiss-cheese like structure. To repair waterlogged filament it can be placed in a food dehydrator at roughly 45C for 6 hours or so (not to be used for food afterward). Some places will suggest using an oven, but these attempts are rarely successful, as domestic ovens are not designed to go so low or heat so evenly and usually leading to a warped spool of dimentionally-inaccurate filament, or a puddle of plastic. 

To prevent filament becoming waterlogged in the first place a few options exist: 
* store filament in a 'dry box': an airtight container with silica gel (or dust-free kitty litter)
* Store filament in re-seal-able sous vide bags with silica gel packets, and suck out the air before storing (/u/billierubencamgirl has had success with [these](https://www.aliexpress.com/item/32859442296.html?spm=a2g0s.9042311.0.0.27424c4ddz2Dgx))