# Base Hive
## Preparing the Arduino Ethernet Board
First we need to make the Arduino Ethernet Board ready to receive code, actuators and sensors. In this project we try to minimize the needed equipment, thus a spare Arduino will be used as an ISP programmer to program the eternet board with a bootloader so it can receive sketches over the eternet cable. 
### Setting up your Arduino Uno as ISP programmer
source: How to make your Arduino an ISP programmer: [Tutorial on Arduino.cc](http://arduino.cc/en/Tutorial/ArduinoISP)
* If an error 'out of sync' pops up when burning the bootloader on your ethernet board: [add a capacitator](http://playground.arduino.cc/Main/DisablingAutoResetOnSerialConnection)
## Using an Arduino Yun/Raspberry Pi
option to use an arduino yun (has an on-board linux computer to do the math), or maybe use a raspberry pi


### Setting the bootloader on the Ethernet board
How to upload sketches over the network to your Ethernet Board: [Tutorial on Freetronics](http://www.freetronics.com/pages/how-to-upload-a-sketch-to-your-arduino-via-a-network#.VDpvh606N2M)
Settings:
* Gateway adress: [How to determine your gateway adress](http://www.cyberciti.biz/faq/how-to-find-gateway-ip-address/)
* Subnet mask: 255.255.255.0
* ip adress of arduino: must be a static adress: connect a ethernet cable to your computer and check the ip adress. This is the one you need.
* mac adress: "As long as you only have one Arduino on your network you can use the default bootloader MAC address. Otherwise make sure you, say, increment the last digit of the default MAC address by one for each Arduino you add to your network."

## Database setup

## Receiving data
### Using radio signals
* [tutorial](http://winavr.scienceprog.com/example-avr-projects/running-tx433-and-rx433-rf-modules-with-avr-microcontrollers.html)
* [tutorial with pics](http://letsmakerobots.com/content/arduino-rf-communication-using-rx-tx-link-modules)
* about choosing a voltage (rf works with 2-12 volts)
### Using an Xbee module