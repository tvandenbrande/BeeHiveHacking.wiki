## Arduino Uno board
* [Good option for Arduino base board](http://www.ebay.com/itm/SainSmart-UNO-R3-Board-ATmega328P-ATmega16U2-Free-USB-Cable-For-Arduino-/300948763268?pt=LH_DefaultDomain_0&hash=item4611f1b284) (€ 6.56): easy to do
* [Build your own arduino from ATmega328P chip](http://www.instructables.com/id/Build-Your-Own-Arduino/) (€ 1.50 + resistors/capacitors): less power consumption


## Components
### Sensors
* relative humidity: [DHT11 sensor](http://www.ebay.com/itm/New-DHT11-Temperature-and-Relative-Humidity-Sensor-Module-for-arduino-good-/261474682300) (€ 2.35 - € 6.95) or DHT22 sensor (only improves accuracy for T)
* temperature: [Thermistor](https://iprototype.nl/products/components/sensors/thermistor) (€ 0.75) | [waterproof tmp sensor](https://iprototype.nl/products/components/sensors/waterproof-tmp-sensor-10k) (€ 2.20) | [DS18B20 Digital temp sensor](https://iprototype.nl/products/components/sensors/waterproof-DS18B20-digital-temp-sensor) (€ 6.95)
* weight: 4 pcs x 50Kg Body Load Cell Weighing Sensor Resistance strain Half-bridge Total (eBay) (€ 6.18)
* sound: [Electrect microfoon](https://iprototype.nl/products/components/sensors/electret-microphone) (€ 1.10)
* sensor protection: [in the wooden honey-frames](http://hivetool.org/w/index.php?title=File:Sensor_protection1.jpg)

### Communication
* RF transmittor: concept well explained, used other parts [homeautomation.org](http://www.homautomation.org/2014/09/26/internet-of-things-measure-environnement-data-with-arduino-and-push-it-to-the-web-via-raspberry-pi-and-nrf24l01/)

### Power
Look into power consumption of the hive node (calculate an estimate). Can this be delivered by batteries and/or solar pv panels?

* Interesting article on choice of power for arduino: [on homeautomation.org](http://www.homautomation.org/2014/04/03/best-ways-to-power-a-arduino-according-to-your-need/)
* reduce power consumption by only using the chip and not the full board: [article on homeautomation.org](http://www.homautomation.org/2014/03/06/running-atmega328-in-a-standalone-mode-without-arduino-shield/). Additional advantage: chip costs about [€ 1.50 on eBay ](http://www.ebay.com/itm/ATmega328P-PU-with-Arduino-UNO-bootloader-ATMEL-Hot-Sale-/171502329424?pt=LH_DefaultDomain_0&hash=item27ee55de50)
* Running your arduino on batteries for over a year: [article](http://hwstartup.wordpress.com/2013/04/15/how-to-run-an-arduino-clone-on-aa-batteries-for-over-a-year-part-2/)
* Joule Thief circuit to go from lower voltages to higher voltages: [Movie on Make](https://www.youtube.com/watch?v=I8W20uwtJ3Y)

## Possible improvements
* Using a realtime clock: [tutorial](http://www.instructables.com/id/Real-Time-Clock-DS1302/) | [eBay](http://www.ebay.com/itm/DS3231-AT24C32-IIC-module-precision-Real-time-clock-module-memory-module-Arduino-/400503978923?pt=LH_DefaultDomain_0&hash=item5d3fe5bbab) (€ 1.17)

## Cost
### Basic Hive Node
* 1 x Arduino Uno: € 6.56
* 1 x DHT11: € 2.35
* 2 x Thermistor: € 1.50
* 1 x waterproof tmp sensor: € 2.20
* 1 x Electret mic: € 1.10
* 1 x weight sensors: € 6.18
* 1 x rF transmittor: € 3.95

total cost: € 23.84 (without resistances, capacitators, wires, ...)

### Improved Hive Node
* 1 x Basic Hive Node: € 23.84
* 1 x real time clock: € 1.17
* 1 x weather station: 
   * 1 x DHT11: € 2.35
   * 1 x waterproof tmp sensor: € 2.20
   * 1 x rain sensor: € ???

total cost: € 28.39