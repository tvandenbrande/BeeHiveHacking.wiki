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

### Option 1: Pushing data to a MySQL database with php parameters
Pushing data through a php-form and adding it this way to the MySQL database: [tutorial](http://www.tweaking4all.com/hardware/arduino/arduino-ethernet-data-push/). 
* Advantages: 
   * basic implementation doesn't require much programming skills
   * most webhosting offers MySQL databases and a php server
* Disadvantages: 
   * postprocessing also in php?
   * Issues with security requires strong php programming skills
   * The delay between two readings is the sum of the “interval” value (10,000 = 10 seconds) and the sum of all the time it took to read the sensors and send the data to the server. You might even need a more advanced timing mechanism if you prefer exact timing – the Arduino does not have a realtime clock so either you have to register a starting time and/or add additional hardware to get a real clock.

### Option 2: using the microSD card
The SD-card on the Ethernet board is used to temporarly store the data. Once in a while the data is uploaded to a server. The [tutorial](http://stratigrafia.org/blog/entries/2013-01-13.html) is only about storing data, not about using the ethernet to upload the data
* Advantages:
   * if ethernet connection get's lost, data is still stored and not lost
   * data can be stored in any text format
* Disadvantages:
   * limited by the SD-card size or the upload interval
   * not yet any insight in uploading (how to do this with arduino)

### Option 3: using a custom made api to send data to
Plot.ly allows for 10 private data files and public realtime plotting [plot.ly](https://plot.ly/workshop/).
* Advantages: 
   * real time plotting is included
   * easy to implement (good tutorials)
* Disadvantages:
   * ownership of data
   * how to implement warnings on the data

### Option 4: switching to Raspberry Pi
If a raspberry Pi will be used as webserver (possible if # of visitors stays limited), one can add a data storage to it and let all the post-processing be done by the raspberry Pi. [tutorial](http://www.instructables.com/id/Raspberry-Pi-Web-Server/)


