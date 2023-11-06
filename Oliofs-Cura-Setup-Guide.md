First of all, take it easy and simple. It's compelling to tweak all the knobs and levers that Cura provides. Giving yourself some time to learn what's what will likely lead to easier success.
Cura's defaults are conservative and somewhat geared to the UltiMaker printer line-up. Some of the defaults are not ideal for other printers.

This guide was revised in November 2023. Feel free to suggest additions and improvements! You can find me on the 3d Printing Discord, I am oliof#1720

### Table of Contents

  * [Which version to use](#which-version-to-use)
  * [Saving and re-using settings](#saving-and-re-using-settings)
  * [Backups](#backups)
  * [Creating printer profiles](#creating-printer-profiles)
  * [Settings](#settings)
  * [Plugins](#plugins)
    + [Disabling built-in plugins](#disabling-built-in-plugins)
    + [Useful extra plugins](#useful-extra-plugins)
    + [Direct Upload](#direct-upload)
  * [God Mode](#god-mode)
  * [Enterprise Mode](#enterprise-mode)

## Which version to use

A lot of printer manufacturers provide a skinned version of Cura with the printers they ship. This is fine and allowed under the open source license (if the manufacturers would release the source code, which often enough they do not), but unfortunately these versions are often outdated and lack the latest features. These versions may be the only source of printer profiles for a given machine, but often community provided profiles in the upstream release match or exceed the quality of these profiles. See [Creating printer profiles](#creating-printer-profiles) below.

My general recommendation is to use the latest stable version of Cura, downloading from the [Cura GitHub releases](https://github.com/UltiMaker/Cura/releases) page for a new install. Cura will prompt you when updates are available. If you are adventurous, you can try out beta and the occassional alpha release -- but only if you know what you are getting yourself into. Some people report that updating Cura can delete your settings, but I have not had that happen to me. See [Backups](#backups) below! 

## Saving and re-using settings

Cura does not only have the concept of print files and printer settings, but also *projects*: You store a print plate with object(s) and the associated settings in a 3mf file. This allows you to save print specific settings without having to deal with a plethora of slightly different default profiles. I strongly recommend using projects to store tweaked/tuned setups for a given print, it makes life much easier.

## Backups

Apart from projects, it's good practice to have backups of your Cura configurations somewhere other than your primary machine to avoid losing tuned profiles and custom settings. Cura has a Cura Backups plugin bundled that backs up your settings to the UltiMaker cloud, which requires registration and login. The backup feature is available free-of-charge as of November 2023. These Cloud backups can also be restored to other machines to sync settings and profiles. Note that while you can only access five backups on the free plan, more are stored. You need to remove more recent backups to access older ones.

## Creating printer profiles

Ultimaker Cura includes many profiles for third party printers. Most of these are provided by the community, and are only vetted by UltiMaker in terms of completeness and compatibility, but not whether they are actually working well with a given third party machine.

As such, you may find yourself in a position where you want to create your own profile from scratch. I strongly recommend making your own profiles without deriving from pre-existing machine profiles. Pre-existing machine profiles may have limits and settings that aren't easily exposed and this can lead to unexpected limitations or behavior.

If you want to modify an existing profile, it may help to use the Import Export CSV Profiles plugin (see below), which may provide an easier way to edit values and re-import them as a new profile.

**Two Caveats**

 1. Cura defaults to a retraction length of 6.5mm. While this is fine for Bowden style printers, make sure to adjust this when using an allmetal hotend and/or direct extruder
 2. When creating a custom printer profile, make sure to set filament diameter. Most current printers use 1.75mm, UltiMakers machines use 2.85mm so that's in their presets. If you set up a multi extruder machine or a two-in-one machine, set the filament diameter for _all_ extruders!

## Settings

 * Filament retraction is set to 6.5mm. This is fine for printers with a Bowden style extrusion system. For direct extrusion you want to reduce this. If you want to use firmware retraction, install the Printer Settings plugin (see below).
 * Support Z distance may need adjustment if you find supports too hard to remove. They are set for soluble supports, where the support Z distance can be quite low.
 * Acceleration control assumes acceleration set to be in mm/s^2. RepRapFirmware (RRF) uses mm/min^2 for acceleration so values will be too low when using RRF based printers.

## Plugins

All the plugins mentioned are available via Cura Marketplace (top right corner of the main Cura window). Please acquaint yourself with the documentation for each plugin for details. Most of the plugins are also available from the developers' github repositories in the form of a `curapackage` file. If you do not want to use the Marketplace, you can install plugins by dragging the `curapackage` onto the main window. In either way, Cura needs to be restarted for plugins to be installed or uninstalled.

### Disabling built-in plugins

Some UltiMaker printer specific plug-ins can slow down startup and can be disabled without issue if you use other printers:

 *  **Firmware Update Checker**:Only supports UltiMaker printers
 *  **Firmware Updater**: Only supports UltiMaker printers
 *  **Ultimaker Digital Library**: Only useful for people using UltiMaker printers with the digital library
 *  **UM3 Network Printing**: Disabling this stops Cura from scanning the network to find UltiMaker printers
 *  **USB Printing**: Disabling this stops Cura from hogging the USB serial port. This is not UltiMaker specific. If you want to print direct from Cura, keep this enabled. I suggest to check out the [Direct Upload](#direct-upload) options below.

To disable these plugins, hit the cogwheel icon on the top right of the marketplace window, search the list, and select "Disable"


### Useful extra plugins

These are some plugins I have found useful in the past. You may not need any or all of them. At the minimum I would recommend the first three.
 * Startup and Settings
   * [Startup Optimiser](https://marketplace.ultimaker.com/app/cura/plugins/fieldofview/StartOptimiser) disables loading of unused profiles. Can speed up startup time considerably. Can cause issues when setting up new printers. Use at your discretion.
   * [Settings Guide](https://marketplace.ultimaker.com/app/cura/plugins/Ghostkeeper/SettingsGuide2) provides extensive tool tip documentation for virtually all settings of Cura. Plugin settings may not be covered.
   * [Printer Settings](https://marketplace.ultimaker.com/app/cura/plugins/fieldofview/PrinterSettingsPlugin ) allow you to use Firmware retract and input acceleration values without using acceleration control, which will massively improve Curas print time prediction.
   * [Import Export CSV Profiles](https://marketplace.ultimaker.com/app/cura/plugins/5axes/ImportExportProfiles) for moving profiles around and modifying them a bit more easily. Alternative to the cloud based backups, but requires more manual setup.
 * Tuning Prints (optional but useful)
   * [Mesh Tools](https://marketplace.ultimaker.com/app/cura/plugins/fieldofview/MeshTools) for simple STL mesh adjustments
   * [Auto-Orientation](https://marketplace.ultimaker.com/app/cura/plugins/nallath/OrientationPlugin) helps find the orientation with the least amount of supports. May not give you best strength, so use with caution.
   * [Cylindric Custom Support](https://marketplace.ultimaker.com/app/cura/plugins/5axes/CustomSupportCylinder) if automatic support generation is not providing satisfactory results, this allows you to make your own.
   * [Tab+ Antiwarping](https://marketplace.ultimaker.com/app/cura/plugins/5axes/TabPlus) adds corner tabs as a way to reduce warping without having to resort to full-sized brims. Alternately, check out [Spoon Antiwarping](https://marketplace.ultimaker.com/app/cura/plugins/5axes/SpoonAntiWarping)
   * [Z Offset Settings](https://marketplace.ultimaker.com/app/cura/plugins/fieldofview/ZOffsetPlugin) allows to set z-offset which can help with print adhesion when you can't zero out your printer or specific filaments require more or less squish than at perfect zero.
 * Debugging (optional but useful)
   * [Extensive Support Logging](https://marketplace.ultimaker.com/app/cura/plugins/UltimakerPackages/ExtensiveSupportLogging) if you want to provide logs when reporting bugs.
 * UI mods
   * [Sidebar GUI](https://marketplace.ultimaker.com/app/cura/plugins/fieldofview/SidebarGUIPlugin) recreates the older sidebar GUI which is preferred by some.
   * [Tabbed Settings](https://marketplace.ultimaker.com/app/cura/plugins/fieldofview/TabbedSettingsPlugin) organizes settings in Tabs. Can be combined with Sidebar GUI. The "Changed settings" tabs often comes handy when searching for settings different from default.



### Direct Upload

For different network printer controllers/GCode Senders, you can install plugins to interface directly with the printer over the network. Please note that if you have multiple printers requiring different of these plugins, it may cause weirdness in the UI when picking an uploader. The plugins also add the ability to control a printer remotely using the builtin remote control features of Octoprint/RepRapFirmware/Klipper

 * [OctoPrint Plugin](https://marketplace.ultimaker.com/app/cura/plugins/fieldofview/OctoPrintPlugin) for use with [OctoPrint](https://www.octoprint.org)
 * [RepRapFirmware Plugin](https://marketplace.ultimaker.com/app/cura/plugins/thomas_kriechbaumer/DuetRRFPlugin) for use with [RepRapFirmware's DWC](https://docs.duet3d.com)
 * [Moonraker Plugin](https://marketplace.ultimaker.com/app/cura/plugins/emtrax/MoonrakerConnection) for use with [Klipper](https://www.klipper3d.org/). For Klipper specific settings, use [Klipper Settings plugin](https://marketplace.ultimaker.com/app/cura/plugins/JJGraphiX/KlipperSettingsPlugin). **NOTE:** If you enable the Klipper Settings plugin, klipper specific plugins will be applied to ALL your printers. This means that for people with different firmwares on different printers this can have unexpected results since things like firmware retract, acceleration and jerk control, and other settings may be applied in klipper dialect and not work for these printers. **Only use if you exclusively use Klipper printers**.

Yes, you can use Octoprint with klipper. In that case, I would recommend to use the Octoprint Plugin.

## God-Mode

This is for people who really want to look inside the sausage factory. If you debug a profile and want to know where a setting actually is derived from, the [God-Mode plugin](https://github.com/sedwards2009/cura-god-mode-plugin) is for you.

## Enterprise Mode

Enterprises can register with Cura as organisations and do all kinds of things that are beyond the scope of consumer use of printers. Be aware that accounts that are assigned to an organisation may not see all plugins on the Marketplace. 