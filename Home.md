Welcome to the Gaggiuino wiki! Please refer to the index structure. 

# INTRO
This is the write up for the GCP install. The need for this is to distinguish variances between the GCP and GC. The code base is exactly the same.

Initially, it is expected your OPV has been tuned to 9bar. This can be done either by purchasing the 9bar spring or cutting down the original until you get 9bar reading from a pressure gauge.

Find out your regional settings. The code can handle either 230v/50Hz (EU/UK) or 120V/60Hz (US). _THIS MUST BE CHANGED/CHECKED ON INITIAL BOOT UP FOR THE ACS SENSOR TO WORK._

# SUMMARY STEPS OF MOD

**Total estimated install time will be based on understanding and experience.**

Below is a pic of the mod with all the components excluding the pressure transducer and load cells (the ACS sensor is shown but we don't need that anymore).

<img src="https://user-images.githubusercontent.com/53577819/154987765-a7e13895-e669-41cf-925c-8b7895a8d6cc.jpg" width="600" height="450">

### Initial
> * Purchase the parts listed, from Ali and expect a wait of 21 days. Any parts purchased anywhere else are done so at your own risk (they've not been tested).
> * Connect test components described in the doc to Arduino - using the expansion board twist the ends of cables and connect to the screw terminals. At this point using DuPont connections is fine but please note later we will solder to the boards or pins.
> * Flash Arduino and LCD with code.
> * Plug in and test - check for a temp reading (it will contain the default offset of 7 degrees which means the initial temp will be room temp -7).

### Base
> * Plan out where the components will sit inside the machine to determine cable length
> * Create piggyback cables. Determine what switch points to piggyback from.
> * Wire in power delivery method - isolate the board using an enclosure or tape it up after wiring.
> * If you have the eco timer, disable it.
> * Swap out thermocouple - ease out the boiler (don't fully remove it) in order to gain more access.
> * Install the max temp board - isolate the board using an enclosure or tape it up after wiring.
> * Place and wire relay - attach the brew thermostat wires to the SSR relay and sit/attach the back plate or relay on the body of the machine, add some thermal paste
> * Re-Wire the steam switch for steam handling - you need to swap the brew thermostat wires (above step) for the steam thermostat wires and bridge the brew thermostat wires together then take some wires from the steam switch to the Arduino.
> * Wire brew switch for continuity 
> * Test.

### Extended
> * Install dimmer - isolate the board using an enclosure or tape it up after wiring.
> * Install the pressure sensor.
> * Install the load cells.

### Finish
> * Make sure all connections are proper i.e, no metal is exposed and well isolated, all soldering is perfect and wrapped in heat-shrink.
> * Flash the Arduino and LCD with the latest version from GitHub (there could have been changes since).
> * Record your first start. Post this to #first-start on discord.
> * Find out your regional settings and set them in the settings of the Arduino.
> * Check all other settings save correctly.
> * Record your first shot. Post this to #first-shot on discord.