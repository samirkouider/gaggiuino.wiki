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
* Max 32GB microSD card

*** 

# 2.0.0 TEST INSTALL
We are not installing inside the machine yet and we are doing minimal soldering at this point. We just want to test as much as we can to make sure we've not got any duds from a base functionality point of view.

We need to understand what goes where. The schematics aren't really rocket science but for someone who's never disassembled or has no experience working with electrical circuits it might get confusing really fast. 

Test the thermocouple/relay combo operation, apply some heat to the thermocouple end and see whether the relay led operates in HIGH/LOW modes.

After testing you should see temp readings on your screen if everything went according to plan (you may get a brew loop and that is expected behaviour if there is nothing connected to A0).

_**Due to the way the Arduino design works as well as the nature of how the on-board ADC functions in order to avoid a loop in regards to the BREW MODE it's required to connect the pins A0 -> GND, this is only needed if the ACS712 sensor board is not connected to the Arduino.**_

Note 1 - No permanent connections are needed during testing so no soldering needed for now.

Note 2 - The 5v/GND Arduino board pins will be shared between all the connected devices.

## 2.0.1 Arduino Config 
Place Arduino into the expansion board the correct way round. Power it through USB adapter for now during the testing phase.

Image of Arduino with pins soldered:

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/arduino-soldering.jpg" width="400" height="250">

Image of expansion with pins (solder from the bottom):

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/expansion.png" width="400" height="250">

Make sure the terminals are correct way round and place the Arduino into the expansion board.

If you have to solder your pins then take the time now to get your soldering perfect. It'll save time in the long run. REFER TO THE APPENDIX *3.0.3 Recommendations* FOR SOLDERING GUIDES!

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/proper-solder.jpg" width="400" height="250">

_**Attention! You are not soldering the Arduino to the expansion board itself. You are only soldering the pins to the Arduino and pins to the expansion board. The Arduino then just sits/connects into the expansion board pins.**_

For the below section you are using **AWG26** cable to connect to the Arduino board. 

## 2.0.2 MAX6675 Config - refer to the appendix 3.2 for component wiring.
You should have bought and received a MAX6675 board which comes with a test thermocouple. We're swapping this for the "C-M4 screw K-Type thermocouple sensor" as this is what will be replacing the original that's in the machine.
 
<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/Max6675-Connections-test.jpg" width="400" height="250">

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/Thermocouple-Connections-test-m4.jpg" width="400" height="250">

## 2.0.3 Nextion Config - refer to the appendix 3.2 for component wiring.
The correct screen size is **2.4**". If yours does not have markings for wiring then please see below image

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/nextion-pins.png" width="400" height="250">

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/nextion-test-basic.jpg" width="400" height="250">

## 2.0.4 Relay Config - refer to the appendix 3.2 for component wiring.
This relay is what manages the temp by cutting the voltage when the thermocouple is at a set temp. 

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/Relay-basic-test.jpg" width="600" height="450">

## 2.0.5 Software Install - Flash Arduino and Nextion

### Arduino Software Upload
Plug the Arduino board in to PC/Mac using the mini USB cable that came with it and upload the code to the Arduino board.
Note: Uploading won't work with the LCD connected

1. Download/Install Arduino IDE
2. Download/Install CH340 USB Driver for the Arduino Nano (the linked driver is the one needed for the knock-off board available through aliexpress)
3. Download the latest version of Gaggiuino.  Copy the unzipped files to an easily accessible location
4. Add Standard Libraries:
* Click Sketch\Include Libraries\Manage Libraries
* Type in the Library name and install most recent version
* Install 2 Libraries:
* * Easy Nextion Library
* * MAX6675 by Ada-fruit
5. Add External Libraries:
* Download Library Zip Files:
* * [ACS712](https://github.com/rkoptev/ACS712-arduino) 
* * [RBD Dimmer](https://github.com/RobotDynOfficial/RBDDimmer)
**Must be UnZipped** UNZIP the files to the Arduino Library folder (default path is located in your local documents folder.  You should see the added libraries from step 4 here as well.)
6. Open Gaggiuino.ino (located in Gaggiuino folder from step 3). If prompted to create a sketch folder, press OK
7. Unplug the LCD from our Arduino Board mock setup
8. Plug the Arduino in via USB cable (must be a data transfer cable, not just a power cable)
9. Set Board, Processor, Port:  Navigate to “Tools” in the top menu: 
* Board: “Arduino Nano”
* Processor: “ATmega328P”
* * Use the “Old Bootloader” version, but results may vary depending on your hardware.
* * When plugged in and the “port” section should be active and something should be selected.  If not manually select the port that contains the Arduino.  Mine was on “Com4”. Try unplugging then plugging in again if it doesn't work.

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/old-boot.png" width="600" height="450">
 
10. Press Upload (***Make sure LCD is UNPLUGGED before uploading otherwise upload will fail***)
11. If upload is Successful, unplug Arduino Board from computer

### Flashing the Nextion LCD Software Upload

_Uploading the LCD ROM code_
Method 1 - Download and unzip the *.tft file on a FAT32(MS-DOS (FAT32)) formatted microSD card and upload on the LCD panel using the onboard card reader.

Method 2 - Open the .HMI file using Nextion Editor and using the File menu upload it on a microSD card

1. Plug LCD back into Arduino Board Setup
2. Locate “nextion-discovery-lcd.tft” or “nextion-basic-lcd.tft” (depends on what you purchased)
3. Copy the file to a FAT32 formatted MicroSD card
* If on Mac for some reason it adds a second file beginning with a "." use terminal to change directory to the microSD and use "rm ._nextion-*YOUR-VERSION*-lcd.tft" to remove that file.
4. Insert MicroSD card into Nextion display
5. Power on the Arduino Board Setup and installation should occur automatically
6. Once “successed” Reboot the Arduino
* At this point you should now see the Gaggiuino project on the LCD
* If your connections are all right (and well secured), you should see a temperature reading from the thermocouple
* Try applying heat with your hand and you should see the temperature respond (if not, I recommend confirming all connections are correct and adequately tightened.  Mine did not respond at first and turned out one of the connections to the Arduino board was not tight enough)
7. If everything looks good, move on to Installing into the Gaggia Classic Pro

_**AGAIN!! Due to the way the Arduino design works as well as the nature of how the on-board ADC functions in order to avoid a loop in regards to the BREW MODE it's required to connect the pins A0 -> GND, this is only needed if the ACS712 sensor board is not connected to the Arduino.**_

(INSERT IMAGE OF EXPECTED RESULTS).

_**At this point if all the above works as expected you're ready to install it all inside the machine. For this we'll need to prepare some splitters that we'll use to connect to the Gaggia internals without introducing any permanent modifications so in the event of a desire to revert to stock it's a few disconnects away!**_

# 2.1.0 INSTALL

***

_**!! WARNING !!**_

_**Do not underestimate the danger of electricity or overestimate your ability to work around it.**_

_**Triple check your machine is disconnected from any power sources, even better just pull the power cable out of it!!!**_

_**Only start working on your machine while it's completely disconnected from the mains power socket, also by agreeing to follow the below guide I cannot be deemed responsible for any of the damage you induce to your house appliances, yourself, your cat, friend or gold fish and it will be entirely your fault! **_

***

At this point you want to undo everything as we will now install into the machine. 

All components except the Arduino and LCD will be internal to the machine. Remember this when wiring the LCD. 
For each of the components we want to start guesstimating on cable length. You can do this by placing components where you want to place them. Close together components can share similar wiring i.e 5v and GND.

## Base Functionality

### 2.1.1 Power Delivery

Take off the top cover of your machine by unscrewing the 2 top screws. Be sure to mark your top left power connector so you don't mix them up (even though it's not that hard to understand which one is which).

Prepare 4 cables with the below specs:

For the two below, the female end will go in Gaggia's front panel and the male end will go to the female end of the splitters detailed further down.
1. * 1 x Black, 18/20AWG about 10cm, male spade end, female spade end

2. * 1 x Red, 18/20AWG about 10cm, male spade end, female spade end

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/prep-psu-cable.jpg" width="600" height="450">

3. 1 x Black splitter, 18/20AWG about 10cm, male end, exposed cable end

4. 1 x Red splitter, 18/20AWG about 10cm, male end, exposed cable end

Connect the front panel cables to any of the free male ends of the splitters as well, black one for the negative cable and red for the positive one (on my machine the positive is having 2 cables crimped together).

UK piggyback from switch locations:

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/UK-piggyback-power.JPG" width="600" height="450">

US piggyback from switch locations:

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/US-piggyback-power.jpg" width="600" height="450">

On your selected power supply see 3.0 Appendix for wiring to the Arduino. 

If using the 5v PS - the 2 AC IN ports will be where one of your red or black piggyback cable go it doesn't matter which way round (yes, you need to fiddle about getting wires in and solder correctly - recommended to trim, twist, tin and apply heat shrink).

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/5v-pd.jpg" width="600" height="450">

**_If you have the ECO version (the machine turns off automatically after 20mins) bridge your brew switch as per below:_**

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/eco-timer-bridge.jpg" width="600" height="350">

Now you're ready to connect everything to the arduino like you did it when testing everything, one piece of advice would be to solder all the Arduino connected cables as during the machine operation there is quite a bit of vibration and that can introduce all sorts of noise/frequent disconnects to certain pins which will lead to unexplained behaviours.

### 2.1.2 Thermocouple and MAX6675 Config 
Detach the boiler (don't remove completely) and replace the original thermocouple with the  MAX6675 to expansion board. Be sure to apply some thermal paste (just a teeny tiny bit) on the thermocouple _**threads**_. Also it is important to barely tighten the m4 bolt at fingertip strength. 

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/Thermocouple-removal.jpg" width="600" height="450">

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/m4-thermo.jpg" width="600" height="450">

### 2.1.3 Relay Config 
Prepare 2 red 15AWG cables you'll use to connect to what was disconnected from the thermostat to the port 1 and 2 of the SSR relay. About 10cm will suffice, one end should be crimped with a male spade connector and the loose end should be bare stripped wire about 2cm exposed and screw down to the relay.  

So you end up having them connected like this:

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/SSR-Relay-wiring.jpg" width="600" height="450">

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/ssr-relay-attached.jpg" width="600" height="450">

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/ssr-test.jpg" width="600" height="450">

## Extended Functionality

### 2.1.3 ACS Sensor Config
While installing the ACS712 Hall current sensor please note in the photo below the way the sensor faces the camera and how the cable passthrough is done with the cable originally connected to the middle slot front panel brew button (1). It's a short cable connecting the brew button with the steam button, we leave it connected to the steam button but the end which was connected to the middle slot of the brew button connects now to the top port of the ACS712 board (1) and then the exit (2) port of the ACS712 board feeds a cable to the original front panel brew button position.

It is important to connect the cables properly as the sensor has a polarity and when incorrectly connected outputs a negative value! Another VERY important aspect is to have the board connected just as shown in the picture (location and position) as well as only the necessary cables connected to the sensor board itself, no additional wires(high or low voltage) should be positioned anywhere around the hall effect sensor as this will most likely create unexpected reads that will confuse the program. A easy way to understand whether your program has false readings is if the shot timer keeps starting randomly when the machine is in idle state.

Image of UK ACS wiring

<img src="https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/ACS-UK-WIRING.jpg" width="600" height="450">

_**INSULATE THE ACS SENSOR BY APPLYING INSULATION TAPE TO THE BACK OF THE BOARD OR PUT IT INSIDE AN ENCLOSURE. TAKE EXTRA CARE AND DO NOT LET EXPOSED METAL TOUCH THE GAGGIA BODY. CONTACT WITH THE STAINLESS STEEL WILL CAUSE DAMAGE AS IT IS A GREAT ELECTRICAL CONDUCTOR!**_

### 2.1.5 RobotDYN Dimmer Config

The image above is provided as a reference to understand how the connection through the dimmer is made, please check whether your dimmer high voltage ports placement differs from the above image before connecting the dimmer, it's very important to feed the IN wires properly.
Installing the pressure transducer. The pressure sensor will be tapping into the hose connecting the pump outlet and the boiler inlet, the way people connect it is up to individuals, i would generally advise to take out the original hose and use the one ordered together with the pressure sensor, cut a similarly sized one out of the bought one and use the rest of the left length as additional transducer buffer.
It's advisable after making the connections and just before connecting the transducer itself turn on the machine and while cold engage the pump to fill the transducer hose with water as well, leaving a lot of air in the system might play funny with the readings.

### 2.1.6 Pressure Transducer Config

# 3.0 Appendix
## 3.0.1 Schematics & Diagrams
### Schematics
[GAGGIA Classic Pro](https://github.com/Zer0-bit/gaggiuino/blob/release-0.2.2/schematics/gcp-schematics.png)

### Diagrams
[GAGGIA Classic Pro](https://github.com/Zer0-bit/gaggiuino/blob/release-0.2.2/schematics/GCP-CONNECTIONS-DIAGRAM.png)

## 3.0.2 Component Wiring 

You can find the defined pins at the top of the .ino file.

A suggestion on wiring; components that are inside same enclosure, the same connection can be linked. i.e solder a cable to the 5v pin then take the other end and solder to the 5V of the other component, from there take one cable to the Arduino. An alternative way is to  solder similar connections and apply heat-shrink before the exit to the machine then take one wire through the machine to the Arduino.

1. POWER DELIVERY RECOMMENDATION

Method 1 - If choosing to power the system using the AC adapter then the Arduino board and all the connected components will receive power by the means of the regulated 5v the AC adapter delivers through the USB port.

| PS | Arduino | 
| --- | --- |
| VCC OUT | 5v | 
| GND OUT | GND |

Method 2 - If powering using the [ 12v ] power supply module + [ 9v ] step-down convertor follow the bellow scheme:

| PS | Arduino | 
| --- | --- |
| 9v | VIN | 
| GND | GND |

All the other boards below will get their power from the arduino 5v / GND pins and it's extrmely important they are powered using those outputs.

2. MAX6675 WIRING

| MAX6675 | Arduino |
| ------- | ------- |
| VCC | 5v |
| GND | GND |
| SCK | D6 |
| SO  | D4 |
| CS  | D5 | 

3. RELAY WIRING 

| Relay | Arduino |
| --- | --- |
| 4 | GND |
| 3 | D8 |

Relay ports [1] and [2] are the high voltage circuit breaker

4. NEXTION WIRING

|Nextion | Arduino|
| --- | --- |
|TX | RX |
|RX | TX |
|VCC | 5v |
|GND | GND |

5. STEAM HANDLING WIRING

| GCP SWITCH | Arduino|
| --- | --- |
| TBD | A7 | 
| TBD | GND |

6. ACS712 SENSOR WIRING

| ACS712 | Arduino |
| --- | --- |
|VCC | 5v |
|GND | GND |
|OUT | A0 |

7. ROBOTDYN DIMMER WIRING

| Dimmer | Arduino |
| --- | --- |
| VCC | 5v |
| GND | GND |
| Z-C | D2 |
| PSM | D9 |

8. TRANSDUCER WIRING

| Transducer | Arduino |
| --- | --- |
| RED | 5v |
| BLACK | GND |
| YELLOW | A1 |

***

## 3.0.3 Recommendations
### Soldering 
* Take your time soldering perfectly (no air balls)
* Use the "Western Union" splice 
* Tin your wires.

SOLDERING GUIDE

<img src=" https://github.com/samirkouider/gaggiuino/blob/release-0.2.2/wiki_images/proper-solder.jpg" width="600" height="450">

### Resources
* GitHub: https://github.com/Zer0-bit/gaggiuino
* Discord: https://discord.com/channels/890339612441063494/890339612441063497
* Soldering 1: https://youtu.be/Fb7ONG08BUk
* Soldering 2: https://youtu.be/Fp37DPZVdRI
* Nextion : https://nextion.tech/faq-items/using-nextion-microsd/

* TODO PROPER CRIMPING OF SPADES
