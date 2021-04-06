[[Home]] > [[Software]] > [[Making Models for 3D Printing]]

Can't find what you want online? Why not design and make it? This page covers the creation of models for 3D Printing.

****Model-making software**** (for printing) is split into a few main categories, depending on your goal: 

Full-resolution, printable poster/infographic [here](https://www.reddit.com/r/3Dprinting/comments/d8n88x/made_another_infographic_for_3d_printing_this_one/)


* **CAD/ CAM/ Parametric Design** is best suited to dimensioned objects, functional objects, fitted parts. [Fusion 360](https://www.autodesk.com/products/fusion-360/students-teachers-educators) is the community favourite in this category (free for non-commercial use, startup exceptions available). Some tutorials can be found here:  [Lars Christensen](https://www.youtube.com/watch?v=A5bc9c3S12g) and [Makers Muse](https://www.youtube.com/watch?v=V8hLVILq3e4&list=PLTCCNNvHC8PC40tcEqaJcgUMb97LNkLIn)

* **Sculpting** is for making organic shapes, soft-surfaces, people, animals, terrain. [Sculpt GL](https://stephaneginier.com/sculptgl/) is the easiest (and free/open source) way to get started. 

* **Hard-Surface Modelling** is best for making non-functional inorganic shapes hard/ flat surfaces, controlled curves. [Tinkercad](https://www.tinkercad.com/) is the easiest way to get started in this space, and [Blender](https://www.blender.org/) is another, more advanced (free/open source) way to go about making this style of mode. [Blender Guru](https://www.youtube.com/watch?v=JYj6e-72RDs) has made a good series of tutorials. [3D Printing Professor](https://www.youtube.com/watch?v=3wy7o0XvuIM&list=PLVybj_7VBHRI75wCfsopofriY4Avh2m4y) has created a series for the absolute beginner with a focus on designing for 3D printing.

* **Scanning** and **Photogrammetry** are also popular methods of generating a 3D model from real life objects. The easiest to get started is using [AliceVision](
https://blog.prusaprinters.org/photogrammetry-2-3d-scanning-simpler-better-than-ever/).

* **Generative Design** and **Topology Optimisation** utilise a computer to either [generate](https://en.wikipedia.org/wiki/Generative_design) or [optimise](https://en.wikipedia.org/wiki/Topology_optimization) a design based on various constraints such as load and fixing points.

These are just the top pics, more options are discussed below, please note that this list is not intended to cover every modelling application, only those that are free/popular with redditors. If you want a more detailed list you can check out the [reprap software list](https://reprap.org/wiki/Useful_Software_Packages#2D_and_3D_CAD_software) or head over to /r/3Dmodeling.

[This image](https://i.imgur.com/BBl4P7S.jpg) explores many open source options, and /u/morphfiend put together a wonderful [collection of tutorials](https://www.reddit.com/r/3Dprinting/comments/bm6wq2/so_you_want_to_learn_x_program/) for many of the programs discussed on this page.

# CAD /CAM/ Parametric Design

CAD excels most with mechanical designs, where the object is defined by measurements, angles, tolerances, quicker to revision

|Program|OS|Price|Notes/Tutorials|
:--|:--|:--|:--|
|[Onshape](https://www.onshape.com/)|Browser|free for public documents with a paid option for private documents.| Some [tutorials](https://www.onshape.com/videos/topic/tutorials), [Tech-Tips](https://www.onshape.com/videos/topic/tech-tips), and [CadSessions](https://www.youtube.com/channel/UCVkrWFAz_F9mYhs3Q1V7ahA/video)|
|[Fusion 360](https://www.autodesk.com/products/fusion-360/students-teachers-educators)| |free for non-commercial use, startup exceptions available|Some tutorials can be found here: [Make Anything](https://www.youtube.com/playlist?list=PLgj62TJvVFSxaR7kAZxt3o8bQtmH0cho0), [Lars Christensen](https://www.youtube.com/watch?v=A5bc9c3S12g), [Makers Muse](https://www.youtube.com/watch?v=V8hLVILq3e4&amp;list=PLTCCNNvHC8PC40tcEqaJcgUMb97LNkLIn), [Start with the basics](https://www.youtube.com/playlist?list=PLmA_xUT-8UlLmTvSAketheHaNQWxNA5yT), [Quick Tips & Best Practices](https://www.youtube.com/playlist?list=PLmA_xUT-8UlIh4hHJDCEDLPi3wQiMrPRY), [Fusion 360 in 90 minutes](https://academy.autodesk.com/course/129267/introduction-cad-learn-fusion-360-90-minutes), [Autodesk Academy](https://academy.autodesk.com/software/fusion-360) and [Fusion 360 Parameters](http://help.autodesk.com/view/fusion360/ENU/?guid=GUID-76272551-3275-46C4-AE4D-10D58B408C20), [how to make parametric Lego pieces in fusion 360](https://www.instructables.com/id/Parametric-Lego-Bricks-in-Fusion-360/)|
|[FreeCAD](https://www.freecadweb.org/)| |free Open Source|Parametric CAD program in active development. Works pretty much like Fusion360 but completely offline. Can be scripted with Python. [Paul Randall](https://www.youtube.com/channel/UCnxMaGMCrWAQgwF61ISRpGw/), [FreeCAD tutorials](https://www.freecadweb.org/wiki/Category:Tutorials), [cad1919](https://www.youtube.com/user/cad1919/playlists), [Invent Box Tutorials](https://www.youtube.com/playlist?list=PL2935W76vRNFvUGefQr3q9P9eezJZyj-u)|
|[DesignSpark Mechanical](https://www.rs-online.com/designspark/mechanical-software)| |Free to use|mechanical modelling tool.|
|[OpenSCAD](http://www.openscad.org/)| |Open source|Syntax based modelling (describe your model in a computer language, the computer renders it. Note: SCAD is not an NP-complete programming language). [Cheat-Sheet](http://www.openscad.org/documentation.html), [Beginners Tutorial](http://edutechwiki.unige.ch/en/OpenScad_beginners_tutorial), [Paul Randall](https://www.youtube.com/channel/UCnxMaGMCrWAQgwF61ISRpGw/), |
|[SolidPython](https://github.com/SolidCode/SolidPython/)| |Open source|Allows 3D models to be written as python programs, the output is OpenSCAD. The advantages of using python are that the full features of a modern language (including OO programming techniques) can be used.|
|[Autodesk Inventor](https://www.autodesk.com/products/inventor/overview)| | |Natively supports STL's, but most often used for subtractive manufacturing methods|
|[Rhino 3D](https://www.rhino3d.com/)| Windows, Mac | Paid | Tutorials: [Basics](http://www.rhino3d.com/getting-started), [Preparing for 3D Printing](https://wiki.mcneel.com/rhino/3dprinting), [Prepare your model for 3D Printing with Rhinoceros](https://www.sculpteo.com/en/tutorial/prepare-your-model-3d-printing-rhinoceros/), [Advanced Rhino and Grasshopper recorded college classes](https://www.youtube.com/user/nsenske/playlists) |
|[STLBuilder](https://github.com/blackcodetavern/STLBuilder)| |Open source|Generate models using mathematical formulas for the position of points in space. Then combine the model parts in a Javascript (the code blocks themselves are again model parts + recursion supported). STL download. |
|[Mandelbulb](https://www.mandelbulb.com/3d-fractal-art-mandelmorphs/)|Windows, Mac emulators|Free|Generate 3D fractals |


A note or reference could be added here about newer lidar capabilities such as the ones available on recent phones|
:--:|

# Sculpting

3D sculpting, think of having a virtual ball of clay, and pinching it, smoothing it, pulling it to make something heavily organic looking such as a person, a creature, etc

|Program|OS|Price|Notes/Tutorials|
:--|:--|:--|:--|
|[Sculpt GL](https://stephaneginier.com/sculptgl/)|browser||Free digital clay sculpting|
|[Sculptris](http://pixologic.com/sculptris)| | |Beginner/kid friendly. [pixologic (near the bottome of the page)](http://pixologic.com/sculptris/), [Mr.Brooks](https://vimeo.com/61128359), [Sculptris cheat sheet](http://members.casema.nl/jw.v.dronkelaar/sculptris_cheat_sheet.pdf)|
|[Meshmixer](http://www.meshmixer.com)| | |Free software to combine/modify models, generate custom support structures, and sculpt as though with clay. [Maker's Muse- https://youtu.be/C9VDKb3W4qA), [Teaching Tech](https://youtu.be/3GGnwDCFfv0), [Sculpteo](https://youtu.be/WwIM4Fp2SgA)|
|[ZBrush](http://pixologic.com/features/)| | | [ZClassroom- https://pixologic.com/zclassroom/), [Zbrushtuts- http://zbrushtuts.com/), [Zbrush for beginners- https://www.youtube.com/watch?v=PO--0h8XHiw), [Edge-CGI 3D tutorials- https://www.youtube.com/user/Edge3Dcgi/playlists), [Twitch for Pixologic- https://www.twitch.tv/pixologic), [flippednormals](https://youtu.be/_yKGfcp2z3k)|
|[Blender](https://www.blender.org/)| | free and open source| [Grant Abbitt -2.7](https://youtu.be/L3XtAFUWNuk), [YanSculpts -2.7](https://youtu.be/N4D6F7mhi4I), [Flipped Normals -2.8](https://www.youtube.com/watch?v=A-Wq8K8icpQ)|
|[3D-Coat](https://3dcoat.com/home/)| | | [alienminefield](https://www.youtube.com/playlist?list=PL17Z03Lf1lyKZsHLvg27ZP0kzVR_mvLpX), [3dcoat learn](https://3dcoat.com/learn/), [gamedev the pipline](https://youtu.be/_Mw3yv3hk38), [Pluralsight (Paid)](https://www.pluralsight.com/courses/3d-coat-getting-started-2487) |
|[Strata Sculpt3d](https://www.strata.com/strata-sculpt-3d-modeling/)| browser | free | Appears to be a spin-off of SculptGL?| 
|Various Programs | | | [Gnomon workshop (Paid)](https://www.thegnomonworkshop.com/) |
|[Sculptura](https://sculptura.app/)| Mac, IOS | Paid (low cost) | robust clay sculpting. Particularly recommended with iPad pro+ apple pen|

# Hard-Surface Modelling

3D modelling when you think of those interesting artistic buildings or those pieces of terrain for on a game table, 3D modelling was behind the scenes, not as heavily defined process as CAD

|Program|OS|Price|Notes/Tutorials|
:--|:--|:--|:--|
|[Tinkercad](https://www.tinkercad.com/)|Browser||Beginner/kid friendly|
|[Blender 2.7](https://www.blender.org/)| | free and open source| [BlenderGuru](https://www.blenderguru.com), [Blendtuts](https://www.blendtuts.com/tutorials/), [CGCookies Blender Basics](https://cgcookie.com/course/blender-basics),[GameDevTV Complete Blender Course(Paid)](https://www.udemy.com/blendertutorial/),[Blender Tutorial](https://www.blender.org/support/tutorials/), [Blender Fundamentals](https://www.youtube.com/playlist?list=PLa1F2ddGya_8V90Kd5eC5PeBjySbXWGK1), [Making Spiralised Vases](https://www.thingiverse.com/thing:3702476) | 
|[Blender 2.8](https://www.blender.org/)| | | [Fundamentals](https://www.youtube.com/playlist?list=PLa1F2ddGya_-UvuAqHAksYnB0qL9yWDO6), [gabbit comprehensive beginners guide](http://gabbitt.co.uk/2.8-beginners-course-1.html), [YanSculpts](https://www.youtube.com/playlist?list=PLvPwLecDlWRD_VK_2INC1VQ18dZdpDwLi), [BlenderGuru 2.8](https://www.youtube.com/playlist?list=PLjEaoINr3zgH1JI7FtPX_Q9OGFhP-HCUV), [CG Masters (Paid)](https://cgmasters.net/training-courses/hard-surface-modeling-in-blender/), [3D Printing Professor](https://www.reddit.com/r/3Dprinting/comments/cuielz/how_to_use_blender_28_to_make_models_for_3d/), [flipped normals, making a lightsaber](https://www.youtube.com/watch?v=Rqv3BDoRjXc), [3D Printing Professor Absolute Beginner's Guide](https://www.youtube.com/watch?v=3wy7o0XvuIM&list=PLVybj_7VBHRI75wCfsopofriY4Avh2m4y) |
|[Orchard](https://3dorchard.com/)|Broswer||Beginner/kid friendly|
|[3D Builder](https://www.microsoft.com/en-us/p/3d-builder/9wzdncrfj3t6?activetab=pivot:overviewtab)|MS 10||Beginner/kid friendly piece of software which is also great for cutting or joining models. Great auto repair functionality and can convert images (such as [logos](https://www.reddit.com/r/3Dprinting/comments/bgu3xj/how_to_convert_a_logo_to_a_3d_model_easily_import/)) into 3D models|
|[Sketchup](https://www.sketchup.com/)|Browser||Sometimes produces [non-manifold](https://www.instructables.com/id/Non-manifolds-Your-Worst-3D-Printing-Nightmare/) models|
|[Makers Empire 3D](https://www.makersempire.com/tour/)|iPad/Android/Mac/Win.|Free to use with a premium option.|Touch-optimized software - usable by students as young as 4.|
|[3DS MAX](https://www.autodesk.com.au/products/3ds-max/overview)| | | [TopHATTwaffle](https://www.youtube.com/playlist?list=PL-454Fe3dQH1WKJEL96bzelfn_2pxYjgf), [Autodesk 3ds max learning channel](https://www.youtube.com/user/3dsMaxHowTos/playlists), [Autodesk getting started in 3DS Max](https://area.autodesk.com/tutorials/series/getting-started-in-3ds-max-2018/), [Edge3Dcgi](https://youtu.be/Q_Ks3QdmfvA), [Arrimus 3d](https://www.youtube.com/playlist?list=PLxt9ZAGPLIpeB8TcHrpzxvEI4Ve3SfZBC)|

# 3D Scanning and Photogrammetry

3D Scanning and Photogrammetry are used to create digital 3D models directly from real-world objects. 

|Program|Style|OS|Notes/Tutorials|
:--|:--|:--|:--|
|[Meshroom/ AliceVision](https://alicevision.org/)|Photogrammetry|Windows, Linux| [Tutorial](https://blog.prusaprinters.org/photogrammetry-2-3d-scanning-simpler-better-than-ever/), [video tutorial](https://www.youtube.com/watch?v=ye-C-OOFsX8)|
|[3DF Zephyr](https://www.3dflow.net/3df-zephyr-pro-3d-models-from-photos/)|Photogrammetry| ||
|[Lhun's solution](https://www.reddit.com/r/3dscanning/comments/8dsixy/_/)|Photogrammetry|Windows, Linux| |
|[FabScan](https://fabscan.org/)| Laser |Raspberry Pi| Open source raspberry pi based laser scanning system| 
|[Strata Foto 3d CX](https://www.strata.com/foto-3d-cx-create-textured-3d-models-from-your-digital-camera/) | | Mac, Windows | Free trial | 
|[OpenScan](https://www.openscan.eu/?lang=en)| | |Lowcost, open source DIY scanner | 
|[Regard3D](http://www.regard3d.org)||Mac||
|[AAScan](https://www.reddit.com/r/3Dprinting/comments/f55gqs/ive_made_completely_3d_printed_3d_scanner_that/)| Photogrammetry |Android|[Thingiverse page](https://www.thingiverse.com/thing:4167615). App and printable files made by /u/redditNewUser2017|

# Generative Design & Topology Optimisation 

Generative Design and Topology Optimisation utilise a computer to either [generate](https://en.wikipedia.org/wiki/Generative_design) or [optimise](https://en.wikipedia.org/wiki/Topology_optimization) a design based on various constraints such as load and fixing points.

|Program|Style|OS|Notes/Tutorials|
:--|:--|:--|:--|
|[Fusion 360](https://www.autodesk.com/products/fusion-360/students-teachers-educators)| |free for anyone earning less than 100k per yr||
|[Altair](https://web.altair.com/generative-design-report)| |free for students||

# The importance of manifold 

When selecting a model you need to ensure they are manifold, meaning they don't have [tiny gaps or reversed faces](https://www.instructables.com/id/Non-manifolds-Your-Worst-3D-Printing-Nightmare/). [Here](https://www.shapeways.com/tutorials/fixing-non-manifold-models) and [here](https://www.sculpteo.com/blog/2017/10/18/how-to-fix-non-manifold-geometry/) are guides on fixing them. You can also try these free, automated services; [Netfabb](https://service.netfabb.com/), and Microsoft's [tool](https://tools3d.azurewebsites.net/) to repair models. Or try importing it into [Sculpt GL](https://stephaneginier.com/sculptgl/) and voxel remeshing (manifold tris) under the topology category.

# Tutorials for goals

* Convert raster [graphic or logo](http://i.imgur.com/NXpJYpI.mp4) like a JPG or PNG into 3d model. Non-windows users can use [this site](https://www.selva3d.com)
* Making [Spiralised Vases](https://www.thingiverse.com/thing:3702476)
* Make topographic maps by using the height maps generated by [jthatch](http://jthatch.com/Terrain2STL/) and then importing the image into Cura.
* Converting brain scans to stls. [Tutorial](https://github.com/miykael/3dprintyourbrain) and can also use [InVesalius](https://invesalius.github.io/) to convert the DICOM file
* [Snap fit joins](https://www.3dhubs.com/knowledge-base/how-design-snap-fit-joints-3d-printing)
* [How to render sliced models](https://www.reddit.com/r/3Dprinting/comments/cvsdw8/the_new_prusaslicer_beta_can_export_toolpath_objs/)
* Splitting large/difficult models to make them printable and adding connectors can be done in [Meshmixer](https://www.youtube.com/watch?v=-3Qgq34OAQo&t=473s), and [Netfabb](https://knowledge.autodesk.com/support/netfabb/learn-explore/caas/CloudHelp/cloudhelp/2019/ENU/NETF/files/GUID-F88D0BDE-D2AA-4147-8050-9BC1741B9D28-htm.html)