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

# 2.0 TEST INSTALL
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

# 2.1 INSTALL
## Base Functions

At this point you actually want to take out all the wires as we will now install into the machine. 

### 2.1.1 Arduino Config 
Place Arduino into the expansion board the correct way round. (INSERT IMAGE)

### 2.1.2 MAX6675 Config 
Connect MAX6675 to expansion board. (INSERT IMAGE)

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
