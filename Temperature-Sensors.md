[[Home]] > [[Electronincs]] > [[Temperature Sensors]]

Temperature Sensors are used to measure the current temperature of a printers heated parts, such as Hotends, Heated Beds, and Enclosures. This sensor is typically a Thermistor, however, RTDs are also used. 

This page is incomplete. You can help by expanding upon it. For more details on how to contribute to this wiki see the [how to contribute](https://github.com/3DprinterDiscord/wiki/wiki/How-to-contribute-to-this-wiki) page.|
:--:|

# Thermistors

A thermistors electrical resistance varies depending on the temperatures it is currently being exposed to. The mainboard measures this resistance and uses the information to calculate the current temperature.

# RTDs

An RTD (Resistance Temperature Detector) is similar to a thermistor except that it is made out of a metal rather than a ceramic or polymer resistive material. They offer a wider range and higher working temperature (often above 400C) than thermistors. The resistance varies with temperature by about half an ohm per degree vs hundreds of ohms per degree with a thermistor. Consequentially dedicated amplifier boards are generally required to use an RTD on a 3D printer. The most commonly used RTDs are the PT100 and PT1000 

# Thermocouples

A thermocouple outputs a temperature dependent voltage which can then be measured and used to calculate its current temperature. This means thermocouples are not drop in replacements for thermistors - additional electronics are required to use thermocouples with a board designed to function with a thermistor.