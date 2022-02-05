# INTRO
This is the initial write up for the GCP. The need for this is to make it clearer for people with the GCP machine and to distinguish some things that vary between the two machines. 

Initially it is expected your OPV has been tuned to 9bar. This can be done either by purchasing the 9bar spring or cutting down the original until you get 9bar reading from a pressure gauge.

Find out your regional settings. The code can handle either 230v/50hz (EU/UK) or US. _THIS MUST BE CHANGED/CHECKED ON INITIAL BOOT UP FOR THE ACS SENSOR TO WORK._

# SUMMARY
Create piggyback cables
Connect components as decried to Arduino
Flash Arduino and LCD with code
Plug in and check temp reading

Start install by swapping out thermocouple
Determine piggyback wires from switches

# 1.0 PARTS
List of parts for both base functionality and the extended functionality.
## Base Parts
> * [Arduino Nano AT328](https://www.aliexpress.com/item/4000903444456.html?spm=a2g0s.8937460.0.0.30012e0enAx90o) - (Welded with Cable)
> * [Arduino Nano Expansion board](https://www.aliexpress.com/item/1005003677441375.html?spm=a2g0s.8937460.0.0.30012e0enAx90o)
> * [2.4" Nextion LCD](https://bit.ly/3CAUzPj) - NX3224F024
> * [MAX6675 thermocouple - this is just for the board
> * C-M4 screw K-Type thermocouple sensor - this is what will be used with the above board and replacement of the one on the machine
> * 40DA SSR Relay
> * Thermo-resistant cables (all of below):
> > * AWG15 1m - black and red
> > * AWG20 1m - black and red
> > * AWG26 5m - black, red, yellow, blue, green, purple and white
> * Spade connectors Male and Female 6.3mm
> * Power Supply (select one of the below methods - could use an old mobile charger if it is above 1.5A):
> > * 5v AC Adaptor
> > * 5v 2A power supply 
> > * 12v Power Supply should work only together with any of the bellow 2 options:
> >>  * 12v to 5v stepdown USB output
> >>  * 12v to 9v stepdown
> * Heat-shrink
> Check through the discord for any additional cable management parts you may like

## Extended Parts
> * RobotDYN dimmer module - Dimmer 4A-400V
> * Hall Current Sensor Module ACS712 - 20A

> * Pressure sensor - 0-1.2Mpa
> > * Fitting - 1/4" NPT threaded to 10mm push fit (PCF)
> > * Fitting - 6mm OR alternatively Fitting - 10mm/PE
> > * Hose - ID 4/5 x OD 9/10mm

# 1.1 TOOLS
List of tools you're going to need for the complete install.

# 2.0 TESTING
## Base Functions
1.01 AX6675 connected to expansion board. The arduino keeps moving about so removed it for now. Long way to go from here 
Image

# 2.1 INSTALL
## Base Functions

## Extended Functions

# 3.0 Appendix
## Soldering 

## Recommendations
* Take your time soldering perfectly (no balls)
* Use the "Western Union" splice 
* Tin your wires.


## Resources
* GitHub: https://github.com/Zer0-bit/gaggiuino
* Discord: https://discord.com/channels/890339612441063494/890339612441063497
* Soldering 1: https://youtu.be/Fb7ONG08BUk
* Soldering 2: https://youtu.be/Fp37DPZVdRI
