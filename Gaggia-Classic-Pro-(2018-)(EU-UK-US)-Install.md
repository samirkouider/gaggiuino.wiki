# 1.0 PARTS
List of parts for both base functionality and the extended functionality.
## Base Parts
* [Arduino Nano AT328](https://www.aliexpress.com/item/4000903444456.html?spm=a2g0s.8937460.0.0.30012e0enAx90o) - (Welded with Cable)
> * [Arduino Nano Expansion board](https://www.aliexpress.com/item/1005003677441375.html?spm=a2g0s.8937460.0.0.30012e0enAx90o)
* [2.4" Nextion LCD](https://bit.ly/3CAUzPj) - NX3224F024
* [MAX6675 thermocouple](https://bit.ly/3ejTUIj) - this is just for the board
* [C-M4 screw K-Type thermocouple sensor](https://bit.ly/3nP1WMm) - this is what will be used with the above board and replacement of the one on the machine
* [40DA SSR Relay](https://bit.ly/33g1Pjr)
* [Thermo-resistant cables](https://bit.ly/3tjSQbI) (all of below):
> * AWG15, 1m, black AND red
> * AWG20, 1m, black AND red
> * AWG26, 5m, black, red, yellow, blue, green, purple AND white
* [Spade connectors Male AND Female 6.3mm](https://bit.ly/2Sjrkhu)

Power Supply (select ONE of the methods below) - could use an old mobile charger if it is above 1.5A
* [5v 2A power supply](https://www.aliexpress.com/item/33012749903.html?spm=a2g0o.9042311.0.0.e1ec4c4deG81E4) - **_Preferred method_**
* [5v AC Adaptor](https://bit.ly/3jWSrKa)
* [12v Power Supply](https://www.aliexpress.com/item/33012749903.html) should work only together with any of the following options: 
> * [12v to 5v stepdown USB output](https://www.aliexpress.com/item/32525175131.html) 
> * [12v to 9v stepdown](https://www.aliexpress.com/item/1005001534605959.html)

* [Heat-shrink](https://bit.ly/2PQdnqt)

Check through the discord for any additional cable management parts you may like

***

## Extended Parts
* [RobotDYN dimmer module - Dimmer 4A-400V](https://bit.ly/3xhTwQy)
* [Hall Current Sensor Module ACS712 - 20A](https://bit.ly/38MCiRv)
* [Pressure sensor - 0-1.2Mpa](https://www.aliexpress.com/item/4000756631924.html)
> * [Fitting - 1/4" NPT threaded to 10mm push fit (PCF10-02)](https://www.aliexpress.com/item/1005001930776512.html?spm=a2g0o.productlist.0.0.763cc5e3C1xqwo&algo_pvid=4e743022-3ba0-4d39-9dc0-ec4f065af906&algo_exp_id=4e743022-3ba0-4d39-9dc0-ec4f065af906-7&pdp_ext_f=%7B%22sku_id%22%3A%2212000018140628355%22%7D&pdp_pi=-1%3B1.86%3B-1%3B-1%40salePrice%3BGBP%3Bsearch-mainSearch)
> * [Fitting - 6mm](https://a.aliexpress.com/_vcLoZM) OR alternatively [Fitting - 10mm/PE](https://www.aliexpress.com/item/4001338085412.html)
> * [Hose - either 4mm/10mm or 5mm/10mm](https://www.aliexpress.com/item/1005003157483270.html?spm=a2g0o.9042311.0.0.e1ec4c4deG81E4)
> * [Clamps](https://www.aliexpress.com/item/1005003341137707.html?spm=a2g0o.9042311.0.0.e1ec4c4deG81E4)
* PTFE aka teflon aka plumbers tape for sealing fittings (cheaper to get from a local hardware store)
* Load Cells - [HX711 AND 500g Load Cells](https://www.aliexpress.com/item/32670225988.html?spm=a2g0o.9042311.0.0.e1ec4c4deG81E4) - _**TWO OF EACH**_

# 1.1 TOOLS
List of **suggested** tools you're going to need for the complete install.
* Heat gun
* Set of screwdrivers
* Multi-meter
* [Soldering iron](https://bit.ly/3tijlOI)
* Wire strippers
* Crimpers
* Pliers 
* Vice grip

# 1.2 Schematics & diagrams

## Schematics
[GAGGIA Classic Pro](https://github.com/Zer0-bit/gaggiuino/blob/release-0.2.2/schematics/gcp-schematics.png)

## Diagrams
[GAGGIA Classic Pro](https://github.com/Zer0-bit/gaggiuino/blob/release-0.2.2/schematics/GCP-CONNECTIONS-DIAGRAM.png)

!! WARNING !!

Do not underestimate the danger of electricity or overestimate your ability to work around it. 
Only start working on your machine while it's completely disconnected from the mains power socket, also by agreeing to follow the below guide I cannot be deemed responsible for any of the damage you induce to your house appliances, yourself, your cat, friend or gold fish and it will be entirely your fault!


POWER DELIVERY RECOMMENDATION

Method 1:

If choosing to power the system using the AC adapter then the arduino board and all the connected componnents will receive power by the means of the regulated 5v the AC adapter delivers through the USB port.

Method 2:

If powering using the [ 12v ] power supply module + [ 9v ] stepdown convertor follow the bellow scheme:
PS	Arduino
9v	VIN
GND	GND
All the other boards will get their power from the arduino 5v / GND pins and it's extrmely important they are powered using those outputs.

STEAM HANDLING

Gaggia Classic:

Disconnect all the steam switch high voltage wires
Bridge the wires connected to the steam switch poles 1 and 2.
Connect steam switch poles 3 and 4 to the arduino nano like in the table bellow using some AWG26 wires.
Make sure you secure all the left disconnected wires so they don't make any accidental contact.
GC - steam handling

GC SWITCH	Arduino
3	A7
4	GND
Gaggia Classic Pro:

gcp - steam handling

GCP SWITCH	Arduino
TBD	A7
TBD	GND
EXTENDED FUNCTIONALITY

Adding the ACS712 hall current sensor is quite straight forward

ACS712	Arduino
VCC	5v
GND	GND
OUT	A0

The high voltage circuit control ports will act as a passthrough for the front panel brew button LIVE wire

Adding the dimmer

Dimmer	Arduino
VCC	5v
GND	GND
Z-C	D2
PSM	D9

Dimmer high voltage circuit control ports will act as a passthrough for the pump LIVE and NEUTRAL wires

Adding the pressure transducer

Transducer	Arduino
RED	5v
BLACK	GND
YELLOW	A1

ATTENTION !!!

As always with such projects common sense should be applied at all times, it's expected people doing such sort of modifications will have some basic understanding.

AGAIN!!! Triple check your machine is disconnected from any power sources, even better just pull the power cable out of it!

BASE FUNCTIONALITY

Take off the top cover by unscrewing the 2 top screws. You should be able to see something similar to the below image minus the SSR relay:

Prepare 2 splitters like in the below image using the AWG15 cable, be sure one splitter to be black(negative) and one red(positive)

Be sure to mark your top left power connector so you don't mix them up ( even though it's not that hard to understand which one is which)

Disconnect all 3 of them as you'll use the midlle and bottom ones for power sharing.

The hardest part will be now in my opinion as you'll have to unscrew the bottom boiler stock thermostat and screw back in the new thermocoule. Be sure to apply some thermal paste on the thermocouple threads. (Just a teeny tiny bit.)

Prepare 2 cables you'll use to connect the cables disconnected from the thermostat to the port 1 and 2 of the SSR relay. Use the red cable for that. They shouldn't be too long, about 10cm will suffice, one end should be crimpled with a male spade connector and the loose end screwed to the relay and attach the relay to the machine case itself, I have no clue what screw size I used as i have just matched one by trial and error lol, but be sure to apply some thermal paste to the SSR backplate that will make contact with the metal case of the machine.

So you end up having them connected like this:


Prepare 2 more 10cm cables( also colour coded accordingly) which should be crimpled with M/F spade connectors at each end, the female end will go in Gaggia's front panel and the male end will go to the female end of the previously prepared (2) splitters, as in the below image:
 
Connect the front panel cables to any of the free male ends of the splitters as well, black one for the negative cable and red for the positive one (on my machine the positive is having 2 cables crimped together).

To power the Arduino system I have used an old 5v mobile charger which I'm sure all of us have laying around. Just solder 2 cables to the 2 ends of the charger and for the other ends use 2 F spade connectors, after which plug them to the remaining 2 splitter (2) ends.


Now you're ready to connect everything to the arduino like you did it when testing everything, one piece of advice would be to solder all the Arduino connected cables as during the machine operation there is quite a bit of vibration and that can introduce all sorts of noise/frequent disconnects to certain pins which will lead to unexplained behaviours.

EXTENDED FUNCTIONALITY

While installing the ACS712 Hall current sensor please note in the photo below the way the sensor faces the camera and how the cable passthrough is done with the cable originally connected to the middle slot front panel brew button (1). It's a short cable connecting the brew button with the steam button, we leave it connected to the steam button but the end which was connected to the middle slot of the brew button connects now to the top port of the ACS712 board (1) and then the exit (2) port of the ACS712 board feeds a cable to the original front panel brew button position.
It is important to connect the cables properly as the sensor has a polarity and when incorrectly connected outputs a negative value! Another VERY important aspect is to have the board connected just as shown in the picture (location and position) as well as only the necessary cables connected to the sensor board itself, no additional wires(high or low voltage) should be positioned anywhere around the hall effect sensor as this will most likely create unexpected reads that will confuse the program. A easy way to understand whether your program has false readings is if the shot timer keeps starting randomly when the machine is in idle state.

PLEASE DON'T FORGET TO INSULATE THE ACS SENSOR WHEN STICKING IT TO THE GAGGIA BODY, STAINLESS STEEL IS A GREAT ELECTRICAL CONDUCTOR!

Installing the RobotDYN dimmer module.

dimmer-install-info

The image above is provided as a reference to understand how the connection through the dimmer is made, please check whether your dimmer high voltage ports placement differs from the above image before connecting the dimmer, it's very important to feed the IN wires properly.
Installing the pressure transducer. The pressure sensor will be tapping into the hose connecting the pump outlet and the boiler inlet, the way people connect it is up to individuals, i would generally advise to take out the original hose and use the one ordered together with the pressure sensor, cut a similarly sized one out of the bought one and use the rest of the left length as additional transducer buffer.
It's advisable after making the connections and just before connecting the transducer itself turn on the machine and while cold engage the pump to fill the transducer hose with water as well, leaving a lot of air in the system might play funny with the readings.


# 2.0.0 TEST INSTALL

We are not installing inside the machine yet and we are doing minimal soldering at this point. We just want to test as much as we can before installing inside the machine. This step makes sure we've not got any duds from a base functionality point of view.
We need to understand what goes where. The schematics aren't really rocket science but for someone who's never disassembled or has no experience working with electrical circuits it might get confusing really fast so I will try to describe it as simple as possible. First let's check that the setup works as expected while outside the machine so you don't have it all installed and realise just afterwards it's not reading any temperature because of a faulty component or the relay doesn't switch between the ON/OFF modes.

The first step will be connecting the MAX6675 module to the arduino board using the pins defined in the code. You can find them defined at the top of the .ino file.

| MAX6675 | Arduino |
| ------- | ------- |
|   VCC   |   5v    |
|   GND   |   GND   |
|   SCK   |   D6    |
|   SO    |   D4    |
|   CS	  |   D5    |

Connect the relay. For now only connect the circuit controlling ports to check whether the relay LED indicates the power states.

Relay	Arduino
4	GND
3	D8
Relay ports [1] and [2] are the high voltage circuit breaker

Plug the arduino board in using the mini USB cable that came with it and upload the code to the arduino board.

Note: uploading won't work with the LCD connected
Nextion LCD wiring

Nextion	Arduino
TX	RX
RX	TX
VCC	5v
GND	GND
Uploading the LCD ROM code

Method 1

 Just copy the *.tft file on a FAT32 formatted microSD card and upload onthe LCD panel using the onboard card reader
Method2

 Open the .HMI file using Nextion Editor and using the File menu upload it on a microSD card
Note: card needs to be FAT32 formatted
After the upload is finished get the card out and power cycle the LCD.

You should see temp readings on your screen if everything went according to plan.

Don't forget to test the thermocouple/relay combo operation, apply some heat to the thermocouple end and see whether the relay led operates in HIGH/LOW modes

Due to the way the Arduino design works as well as the nature of how the on-board ADC functions in order to avoid a loop in regards to the BREW MODE it's required to connect the pins A0 -> GND, this is only needed if the ACS712 sensor board is not connected to the Arduino.
At this point if all the above works as expected you're ready to install it all inside the machine. For this we'll need to prepare some splitters that we'll use to connect to the Gaggia internals without introducing any permanent modifications so in the event of a desire to revert to stock it's a few disconnects away!



Note 1 - no permanent connections are needed during testing so no soldering needed for now.

Note 2 - the 5v/GND Arduino board pins will be shared between all the connected devices.

## Base Functions

### 2.0.1 Arduino Config 
Place Arduino into the expansion board the correct way round. (INSERT IMAGE)

### 2.0.2 MAX6675 Config 
Connect MAX6675 to expansion board. (INSERT IMAGE)

### 2.0.3 Relay Config 
Connect relay to the expansion board. (INSERT IMAGE)

### 2.0.4 Finalise test config
Flash the Arduino and nano with the code.
(INSERT HOW TO WITH IMAGES)
Test (INSERT IMAGE OF EXPECTED RESULTS).

# 2.1.0 INSTALL
At this point you want to undo everything as we will now install into the machine. 

All components except the Arduino and LCD will be internal to the machine. Remember this when wiring the LCD. 
For each of the components we want to start guesstimating on cable length. You can do this by placing components where you want to place them. Close together components can share similar wiring i.e 5v and GND.

## Base Functions

### 2.1.1 Arduino Config 
Place Arduino into the expansion board the correct way round. (INSERT IMAGE)

### 2.1.2 Thermocouple and MAX6675 Config 
Detach the boiler (don't remove completely) and replace the original thermocouple with the  MAX6675 to expansion board. (INSERT IMAGE)

### 2.1.3 Relay Config 
Connect relay to the expansion board. (INSERT IMAGE)

### 2.0.4 Finalise test config

## Extended Functions

# 3.0 Appendix
## Soldering 
* Take your time soldering perfectly (no balls)
* Use the "Western Union" splice 
* Tin your wires.

## Resources
* GitHub: https://github.com/Zer0-bit/gaggiuino
* Discord: https://discord.com/channels/890339612441063494/890339612441063497
* Soldering 1: https://youtu.be/Fb7ONG08BUk
* Soldering 2: https://youtu.be/Fp37DPZVdRI
