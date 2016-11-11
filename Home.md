Welcome to the LoRa_Projects wiki!

What is LoRa?

LoRa, proprietary, CSS modulation (chirped spread spectrum) technology used for LPWAN patented by Semtech by LoRa Alliance used by LoRaWAN.

Where can I learn about the bigger picture of LoRa and LoRaWAN?

https://www.lora-alliance.org/



The "examples" folder contains the original reference code from Libelium Comunicaciones Distribuidas S.L. 
The folders "SX_01a_TX_LoRa" and "SX_01b_RX_LoRa" contain modifications to construct an Amateur Radio LoRa Beacon. 

NOTE: 902 MHz - 928 MHz is the 33 cm Amateur Radio Band in the USA.

When LoRa is used under FCC Part 15 frequency hopping is a requirement. Most of the time the packets are AES encrypted.

This is a given if an upper layer protocol called LoRaWAN is also part of the implementation. The Amateur Radio LoRa Beacon code does the following:

NO ENCRYPTION IS USED. Transmissions are completely in the clear for two reasons. You can apply FCC Part 97 rules thus allowing operation on a single frequency making it easy to conduct RF propagation studies. An encrypted beacon would not permit use by the entire Amateur Radio community.

The following is a list of parts used to construct this project. It is not an advertisement or endorsement. It is here to allow an interested party to construct the project. Please remember that if you are the first person constructing such a beacon, you must build 2. The same target hardware that is used as the transmitter can also be used as the receiver.


This list is for one device:

1) Arduino UNO - available from multiple vendors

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

![Prototype_photo_2](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/20161015_101440.jpg?raw=true)

![Prototype_photo_3](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/20161015_101702.jpg?raw=true)

The following are photos of one unit in a plastic project box of unknown origin:

![unknown_mfgr_1](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/20161105_160539.jpg?raw=true)

![unknown_mfgr_2](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/20161105_160628.jpg?raw=true)


These are photos of the unit constructed using the Twin Industries P/N B30-7100 plastic project enclosure.

![B30-7100_1](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/Using_B30-7100_project_box-1.jpg?raw=true)

![B30-7100_2](https://github.com/fcolumbu/LoRa_Projects/blob/master/Hardware_Photos/LoRa_for_Arduino/Using_B30-7100_project_box-2.jpg?raw=true)