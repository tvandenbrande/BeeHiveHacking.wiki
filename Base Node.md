# Base Hive
Two options could be used. The current option relies on an Arduino Ethernet board to receive the signals from the [hive nodes](../Hive-nodes) and to upload this data to a server. Post-processing of the data, triggering warning signals and other operations will be run on the server side. In the next step one could replace the arduino Ethernet with an Arduino Yun or Raspberry Pi that can take over this tasks from the server. 

## Arduino Ethernet Board
First we need to make the Arduino Ethernet Board ready to receive code, actuators and sensors. In this project we try to minimize the needed equipment, thus a spare Arduino will be used as an ISP programmer to program the eternet board with a bootloader so it can receive sketches over the eternet cable. 
### Setting up your Arduino Uno as ISP programmer
source: How to make your Arduino an ISP programmer: [Tutorial on Arduino.cc](http://arduino.cc/en/Tutorial/ArduinoISP)
* If an error 'out of sync' pops up when burning the bootloader on your ethernet board: [add a capacitator](http://playground.arduino.cc/Main/DisablingAutoResetOnSerialConnection)

### Setting the bootloader on the Ethernet board
How to upload sketches over the network to your Ethernet Board: [Tutorial on Freetronics](http://www.freetronics.com/pages/how-to-upload-a-sketch-to-your-arduino-via-a-network#.VDpvh606N2M)
Settings:
* Gateway adress: [How to determine your gateway adress](http://www.cyberciti.biz/faq/how-to-find-gateway-ip-address/)
* Subnet mask: 255.255.255.0
* ip adress of arduino: must be a static adress: connect a ethernet cable to your computer and check the ip adress. This is the one you need.
* mac adress: "As long as you only have one Arduino on your network you can use the default bootloader MAC address. Otherwise make sure you, say, increment the last digit of the default MAC address by one for each Arduino you add to your network."

### Receiving RF signals
Works up to 150m distance. 
* [tutorial](http://winavr.scienceprog.com/example-avr-projects/running-tx433-and-rx433-rf-modules-with-avr-microcontrollers.html)
* [tutorial with pics](http://letsmakerobots.com/content/arduino-rf-communication-using-rx-tx-link-modules)
* about choosing a voltage (rf works with 2-12 volts)

### Using an Xbee module
Another option is to use Xbee to transfer the data (larger range)

## Database setup
### Questions to consider
* Q1: How will the database be made? In what form is data stored?
* Q2: How do we upload the data from different hives?

### Possible answers
* A1: 
   * option 1: MySQL database and php page to post data: [tutorial](http://www.tweaking4all.com/hardware/arduino/arduino-ethernet-data-push/). Advantages: easy to implement, disadvantages: postprocessing and security will be difficult. 


