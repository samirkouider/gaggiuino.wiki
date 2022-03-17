* [Pressure sensor - 0-1.2Mpa](https://www.aliexpress.com/item/4000756631924.html) - this is a 1/4 male fitting. It may come as an NPT or BSP thread.
> * [Original Saeco Hose 5mm x 8.9mm](https://www.google.com/search?q=Saeco+gaggia+Hose+-+5mm+x+8.9mm&client=safari&rls=en&sxsrf=APq-WBulZ10GbaUDHw8hSSywU_kfWhUkaw%3A1647518779055&ei=OyQzYr_eAqCChbIP6JCegAc&ved=0ahUKEwj_59fcjc32AhUgQUEAHWiIB3AQ4dUDCA0&uact=5&oq=Saeco+gaggia+Hose+-+5mm+x+8.9mm&gs_lcp=Cgdnd3Mtd2l6EANKBAhBGAFKBAhGGABQ5gNY3iZg2iloA3AAeACAAXKIAc8HkgEEMTIuMZgBAKABAcABAQ&sclient=gws-wiz) - you'll need to source this unfortunately. Any other hose has been tested and all terrible quality.
> * Sensor fitting 90 degree - 1/4” female/female - [BSP](https://www.aliexpress.com/item/4000092502952.html?spm=a2g0o.order_list.0.0.21ef1802nVNa9X) AND [NPT](https://www.aliexpress.com/item/4000092502952.html?spm=a2g0o.order_list.0.0.21ef1802nVNa9X)
> * Female NPT to male BSP adapter [No. 28](https://www.aliexpress.com/item/1005002977910345.html?spm=a2g0o.order_list.0.0.21ef1802nVNa9X) - check spec list No. 28 is 1/4" NPT female to 1/4" BSP male
> * Barbed fitting [6mm barb x 1/4" female](https://www.aliexpress.com/item/33059380672.html?spm=a2g0s.8937460.0.0.1b8e2e0ernl8fd)
> * T fitting - [6mm](https://www.aliexpress.com/item/1005002824056823.html?spm=a2g0o.order_list.0.0.21ef1802nVNa9X)
> * Clamps - [100pcs and plier](https://www.aliexpress.com/item/1005003341137707.html?spm=a2g0o.9042311.0.0.e1ec4c4deG81E)
> * PTFE aka Teflon aka plumbers tape for sealing fittings (cheaper to get from a local hardware store)

### 2.1.7 Pressure Transducer Config
Installing the pressure transducer. The pressure sensor will be tapping into the orange braided hose connecting the pump outlet and the boiler inlet. I would generally advise to take out the original hose and use the one ordered together with the pressure sensor, cut a similarly sized one out of the hose purchased and use the rest of the left length as additional transducer buffer.

It's advisable after making the connections and just before connecting the transducer itself turn on the machine and while cold engage the pump to fill the transducer hose with water as well, leaving a lot of air in the system might play funny with the readings (please be careful to do this outside the machine as water spill out...).

**Fit each threaded part with a turn or two of PTFE tape do not over do it!**

**Fittings should be well tight. The hose ends pushed all the way to the end of the barbs. Clamps should be couple mm from ends and really tightly clamped**

1. Fit 90 degree fitting to transducer tightly
2. On other side of fitting, add (if needed) - NPT thread adapter - or - straight to fitting tightly the BSP 6mm barb
3. Determine correct length of hose so that you can run some along the wall then bend to where your tee fitting will be. Cut to length
4. Run each end of the hose under hot water, attach the hose to the 6mm from above and the other end to 6mm barbed tee. Position and compress the clamps on each barb near the edges tightly
5. Determine the correct length and position of barbed tee on original hose no need to remove the hose just cut a portion out
6. Add each end of hose to the barbed tee with clamps and secure
7. Fitting done 

Fittings should be well tight. The hose ends pushed all the way to the end of the barbs. Clamps should be couple mm from ends and really tightly clamped

Secure the transducer in corner of the machine with some foam padding. Secure your hose for funnel space with clips attached to machine with double sided tape

(INSERT IMAGES - of pressure transducer set up)

Please use the tables in **3.0.2 Appendix - Component Wiring** for details on RED, BLACK andYELLOW wire connections to the Arduino. 

### 2.1.8 Load Cells Config
_**TO DO**_

### 2.1.9 Finish
***
If you haven't already, you're ready to connect everything to the Arduino. Use 3.0.2 Appendix for **Component Wiring** tables. 

One piece of advice would be to solder all cables to their respective boards as during the machine operation there is quite a bit of vibration which can introduce noise/frequent. This can lead to unexplained behaviours.

Any components sitting next to each other can have their equivalent pins linked with a cable.

You will be expected to solder similar pins i.e. GND and 5v together in order to fit into and screw down on the expansion board terminals.
***

On first start up record and send to #first-start channel of discord. This helps with diagnosing issues.

Remember to change and save your correct region settings.

Configure you PP and PI settings and get prepped for a shot if all is well. Record and upload to #first-shot on the discord. 

All going well, feel like an absolute coffee titan each and every time you pull a shot.

# 3.0 Appendix
## 3.0.1 Schematics & Diagrams
### Schematics
[GAGGIA Classic Pro](https://github.com/Zer0-bit/gaggiuino/blob/release-0.2.2/schematics/gcp-schematics.png)

### Diagrams
[GAGGIA Classic Pro](https://github.com/Zer0-bit/gaggiuino/blob/release-0.2.2/schematics/GCP-CONNECTIONS-DIAGRAM.png)

## 3.0.2 Component Wiring 
You can find the defined pins at the top of the .ino file.

A suggestion on wiring; components that are inside same enclosure, the same connection can be linked i.e. solder a cable to the 5v pin then take the other end and solder to the 5V of the other component, from there take one cable to the Arduino. An alternative way is to  solder similar connections and apply heat-shrink before the exit to the machine then take one wire through the machine to the Arduino.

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

All the other boards below will get their power from the Arduino 5v / GND pins and it's extremely important they are powered using those outputs.

2. MAX6675 WIRING

| MAX6675 | Arduino |
| ------- | ------- |
| VCC | 5v |
| GND | GND |
| SCK | D6 |
| SO  | D4 |
| CS  | D5 | 

3. RELAY WIRING 

| RELAY | ARDUINO |
| --- | --- |
| 4 | GND |
| 3 | D8 |

4. NEXTION WIRING

| NEXTION | ARDUINO |
| --- | --- |
|TX | RX |
|RX | TX |
|VCC | 5v |
|GND | GND |

5. STEAM HANDLING WIRING

4 & 5 are the switch points from 2.1.4 Steam Config

| GCP SWITCH | ARDUINO |
| --- | --- |
| 4 | D7 | 
| 5 | GND |

6. CONTINUITY WIRING

| BREW SWITCH | ARDUINO |
| --- | --- |
|TOP | GND |
|BOTTOM | A0 |

7. ROBOTDYN DIMMER WIRING

| DIMMER | ARDUINO |
| --- | --- |
| VCC | 5v |
| GND | GND |
| Z-C | D2 |
| PSM | D9 |

8. TRANSDUCER WIRING

| TRANSDUCER | ARDUINO |
| --- | --- |
| RED | 5v |
| BLACK | GND |
| YELLOW | A1 |

9. LOAD CELLS

TO DO

***

## 3.0.3 Recommendations
### Soldering 
* Take your time soldering perfectly
* Use the "Western Union" splice to link wires (GND and 5v)
* Tin your wires to make them easier to solder.

<img src="https://user-images.githubusercontent.com/53577819/154989813-02169bfd-99c6-4695-a255-67f93cf57097.jpg" width="600" height="450">

<img src="https://user-images.githubusercontent.com/53577819/154989830-7402a644-e4f8-489b-82db-735552c757df.jpg" width="600" height="450">

<img src="https://user-images.githubusercontent.com/53577819/154989847-822f76da-f33a-455e-95d1-ff173c4f1b8e.jpg" width="600" height="450">

### Resources
* GitHub: https://github.com/Zer0-bit/gaggiuino
* Discord: https://discord.com/channels/890339612441063494/890339612441063497
* Soldering 1: https://youtu.be/Fb7ONG08BUk
* Soldering 2: https://youtu.be/Fp37DPZVdRI
* Crimping : https://youtu.be/nvPESov0HbY
* Nextion : https://nextion.tech/faq-items/using-nextion-microsd/