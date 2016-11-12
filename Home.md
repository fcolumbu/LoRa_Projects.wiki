### **Welcome to the LoRa_Projects wiki!**

**What is LoRa?**

LoRa, proprietary, CSS modulation (chirped spread spectrum) technology used for LPWAN patented by Semtech by LoRa Alliance used by LoRaWAN.

**Where can I learn about the bigger picture of LoRa and LoRaWAN?**

https://www.lora-alliance.org/



The "examples" folder contains the original reference code from Libelium Comunicaciones Distribuidas S.L. 

The folders "SX_01a_TX_LoRa" and "SX_01b_RX_LoRa" contain modifications to construct an Amateur Radio LoRa Beacon.

## _**Please remember to edit SX_01a_TX_LoRa.ino **_
## _**Lines 41, 44, and 45 to send your callsign and location information.**_
 
`char message0 [] = "Packet 1, CQ CQ CQ de WA2KWR";`

`char message3 [] = "Packet 2, LoRa Beacon de WA2KWR, Morgan Hill, CA 95037 USA";`

`char message4 [] = "Packet 3, LoRa Beacon de WA2KWR, Grid: CM97ed"; `


There were also a few fixes to the LoRa Arduino libraries to allow them to compile using newer versions of the Arduino IDE and to enable an RSSI indication when a valid packet is received.

NOTE: 902 MHz - 928 MHz is the 33 cm Amateur Radio Band in the USA.

When LoRa is used under FCC Part 15 frequency hopping is a requirement. Most of the time the packets are AES encrypted.

This is a given if an upper layer protocol called LoRaWAN is also part of the implementation. 

The Amateur Radio LoRa Beacon code does the following:

NO ENCRYPTION IS USED. Transmissions are completely in the clear for two reasons. You can apply FCC Part 97 rules thus allowing operation on a single frequency making it easy to conduct RF propagation studies. An encrypted beacon would not permit use by the entire Amateur Radio community.

For more details of the FCC regulation please refer to §97.203 Beacon station. http://www.arrl.org/part-97-text

The following is a list of parts used to construct this project. It is not an advertisement or endorsement. It is here to allow an interested party to construct the project. 

**Please remember that if you are the first person constructing such a beacon in your area, you must build 2 -- a LoRa beacon transmitter and a LoRa beacon receiver. **

The same target hardware that is used as the transmitter can also be used as the receiver.


**This list is for one device:**

1) Arduino UNO - available from multiple vendors

1) 9 VDC wall pack adapter suitable for Arduino for your base station beacon transmitter - available from multiple vendors

1) LoRa Radio Shield for Arduino - 900 / 915 MHz by Cooking Hacks - 3 piece kit sold on Amazon.com
   https://www.amazon.com/gp/product/B019CQOBVQ/ref=oh_aui_detailpage_o06_s00?ie=UTF8&psc=1
   (The assumption is that once you move from using the "rubber duck antenna" included in the kit,
   you will likely want to have standard SMA connectors to experiment with efficient antennas such as the ones
   shown in the photos.)

1) SMA female jack to RP SMA male right angle pigtail cable RG178 15cm 6inch - sold on Amazon.com
   https://www.amazon.com/gp/product/B01CWJ4MFK/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1

1) Project Enclosure - Twin Industries P/N B30-7100 - available from multiple vendors




When this project was initially started, the first device was assembled on an Adafruit Arduino prototype assembly as follows:

![Prototype_photo_1](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/20161015_101259.jpg?raw=true)

Notice the use of an RP-SMA to standard SMA adapter as the Libelium Xbee module has an RP-SMA antenna.

![Prototype_photo_2](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/20161015_101440.jpg?raw=true)

![Prototype_photo_3](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/20161015_101702.jpg?raw=true)

The following are photos of one unit in a plastic project box of unknown origin:

![unknown_mfgr_1](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/20161105_160539.jpg?raw=true)

![unknown_mfgr_2](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/20161105_160628.jpg?raw=true)




These below are photos of the unit constructed using the Twin Industries P/N B30-7100 plastic project enclosure.

![B30-7100_1](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/Using_B30-7100_project_box-1.jpg?raw=true)

![B30-7100_2](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/Using_B30-7100_project_box-2.jpg?raw=true)

## **So you really want your beacon signal to go the distance...**

Here are a few important things to consider:

1) By some definitions, 900 MHz is the lower end of the microwave radio spectrum so please treat it as such. The power levels are low, 100 mW or less so you must use a very low loss microwave grade coax.

2) Keep the coax runs short - 50 feet or less of LMR-400 terminated with N-connectors. DO NOT USE PL259's!

3) Keep your flexible coax as short as possible - 2 to 3 feet max - use a teflon jacketed RG178 or equivalent with SMA connectors.

4) Elevation above surrounding terrain and structures is your friend. If your antenna is inside a structure, be sure that it is not a "Faraday cage." The signal will not do well inside a stucco walled structure with wire mesh lathe or aluminum siding.

5) Safety - Note the use of a suitable gas discharge static suppressor / lightning arrestor with a copper ground wire tied to the structure's building ground rod.  

The antenna shown below is a 5 dBi omni-directional vertical antenna inside and high in the rafters of a wood frame garage. The structure is at an elevation of 450 feet above mean sea level (MSL). 

![Base_Omni_Vertical](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/Base_station_5_dB_Omni_Vertical.jpg?raw=true) 

## OK the beacon and receiver work. Now what?

You can make use of this data using a free application from Google called "Google Earth."

Here is an example:
![Google_Earth](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/Beacon_Propagation_Study_using_Google_Earth.jpg)

## What else is possible?

As you may have observed, the project boxes chosen were not a tight fit for good reason.

Here are some of the possibilities:

1) Add another sensor at the beacon transmitter such as one that measures temperature and / or barometric pressure. Modify the code to read it and send the data in one of the packets.

2) Remember, this device is now being operated as a licensed Amateur Radio station. You could drive a small amplifier to give the beacon more power. FCC rules allow this to be as high as 100 W but this technology does not need anything remotely approaching that power level.

3) Perhaps, this technology can evolve into a next generation APRS. Remember the hardware platforms are actually transceivers.


**### LATEST PERFORMANCE REPORT:**

11/12/16

With the base station antenna as shown in the above photo and no amplifier on the beacon, i.e. 20 dBm or 100 mW, a successful beacon reception was realize at a distance of 5.7 km (3.5 mi.) just setting the receiver on the car dashboard and using a "rubber duck" antenna. 