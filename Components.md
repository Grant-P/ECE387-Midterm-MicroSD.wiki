# Components

## Arduino Uno
![Arduino Uno](https://cdn.sparkfun.com//assets/parts/6/3/4/3/11021-01c.jpg)
### Description
16 MHz Microcontroller with ATMega328 microprocessor.

### Manufacturer and Part
Arduino AG

Arduino Uno R3, USB connector, Arduino IDE: ~20 USD

[Official Website](https://www.arduino.cc/)

## MicroSD Adaptor
![MicroSD Adaptor](http://www.elabpeers.com/media/catalog/product/cache/1/image/800x800/9df78eab33525d08d6e5fb8d27136e95/i/m/img_9400.jpg)
### Description
Circuit board for providing synchronous serial communication to and from and provide power to a MicroSD storage device.
### Manufacturer and Part
Manufacturer and part number unavailable.  A part similar to the one used is available at [GearBest.com](http://www.gearbest.com/other-accessories/pp_218078.html?currency=USD&vip=760238&gclid=CjwKEAjwqZ7GBRC1srKSv9TV_iwSJADKTjaDA2gLMeNo7ahry6MWH27X2wK7qTv0qtd5IfVghoR9CxoCYBLw_wcB): 1~2 USD

### Pins
	CS – Chip Select.  Essentially an “access-enable” switch.  One state (usually active-low) means the chip will receive and respond to the signals coming from MOSI.  Otherwise, it ignores all signals at the input pins.  Useful when dealing with multiple chips, this means only a single MOSI, MISO and SCK can be used to communicate with multiple chips, by activating only the CS for the chip you want to interface with at that time.
	SCK – Serial Clock.  An oscillating signal that tells the receiver exactly when to sample the bits coming to the chip through the MOSI connection.
	MOSI – Master Out/Slave In.  Serial communication from the master (the Uno) to the slave (the MicroSD adaptor).  Used to write data to the MicroSD, for example.
	MISO – Master In/Slave Out.  Serial communication from the slave to the master.  Used to send data from the MicroSD to the master, for example.
	VCC/GND – 5V power supply which an onboard regulator lowers to 3.3V, and common ground.

## Liquid Crystal Display
![Liquid Crystal Display](http://www.site2241.net/lcm1602c/LCM1602C_front.jpg)
### Description
LCD module with 2 rows of 16 characters
### Manufacturer and Part
Madell Technology Corporation

LCM1602C: 8~20 USD

[Data sheet](http://www.ntscope.com/LCD1602C.html).

### Pins
Pins are numbered from left to right, looking at the module as shown in the above image (Looking at the side with the display and rotating to place the pins in the upper left).

	1 – VSS.  Ground for logic.
	2 – VDD.  Power supply for logic.
	3 – VO.  Power supply for LCD Drive.
	4 – RS.  Register selection.
	5 – R/W.  Read/write selection.
	6 – E.  Enable signal for the module.
	7-14 – DB0-7.  Data Bus lines for parallel transfer of data to the module.
	15 – LEDA.  Power supply for the backlight (+).
	16 – LEDK.  Power supply for the backlight (-).


## Additional Electronic Components
2 x 10 kΩ rotating potentiometers

1 x 10 kΩ resistor

1 x 330 Ω resistor

1 x push button switch

1 x 100 μF capacitor (optional)

Miscellaneous wires
