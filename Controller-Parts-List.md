# The Controller Parts List
The controller comprises of a main board unit housing an Arduino Nano, buttons and an OLED screen. This unit also houses the main power supply for the entire system.

### The Board Schematics
The latest iteration of the board can be ordered from [Aisler here](https://aisler.net/bionicmunky/production/wired-controller-e45f4e2c-92b9-4482-9440-234ea6e3eaef).

### - RJ45 Sparkfun 8-Pin PTH Connector
![](https://proto-pic.co.uk/wp-content/uploads/2016/05/PPPRT-00643_RJ45_PTH_Connector_01.jpg)

This connector is used as the transmission port from the controller to the stop plate. 

[Order it here!](https://proto-pic.co.uk/product/sparkfun-prt-00643-rj45-8-pin-connector/)

### - OLED Display Module 12864 128 x 64 Pixel LCD Yellow Blue I2C Board
![](https://m.media-amazon.com/images/I/61jwGkDnvgL._SX522_.jpg)

> Pins must be in order of vcc, gnd, scl, sda

This OLED is used as the main display for the controller. It is possible to get alternatives however the main unit is designed with this display in mind.

[Order it here!](https://www.amazon.co.uk/Display-SSD1306-Self-Luminous-Compatible-Raspberry/dp/B08ZKVMDHB/ref=sr_1_21?crid=Y2NWUYFYC0KS&keywords=ssd1306&qid=1651323952&sprefix=ssd1306%2Caps%2C61&sr=8-21)

### - OMRON Top Actuated Switches B3F1052


These switches are used for the front panel of the controller, providing a simple tactile response for user interaction.

[Order it here!](https://uk.farnell.com/omron/b3f1052/switch-projected-6x6x7-3-150gf/dp/1960942?gclid=Cj0KCQjwvLOTBhCJARIsACVldV1GzrgB0EHBB5_QqftJduh6oATWEfBkX9Z_LVQGwQuIM-ntg3ePpA0aAtvNEALw_wcB&mckv=siRoRw7tn_dc%7Cpcrid%7C378055958372%7Ckword%7Cb3f-1052%7Cmatch%7Cp%7Cplid%7C%7Cslid%7C%7Cproduct%7C%7Cpgrid%7C5283605768%7Cptaid%7Caud-140011313829:kwd-315397146865%7C&CMP=KNC-GUK-GEN-SKU-MDC-Test787)

### - OMRON Side Actuated Switches B3F-3100
These switches are used for the side panel of the controller, providing a simple tactile response for user interaction.

[Order it here!](https://uk.farnell.com/omron/b3f-3100/switch-spno-0-05a-24v-pcb-0-98n/dp/959704?ost=b3f-3100)

### - E SWITCH Slide Switch EG1213
> Revised as old part is no longer available

This switch is used as the main on/off switch for the controller, providing a simple solution for powering the controller.

[Order it here!](https://uk.farnell.com/e-switch/eg1213/switch-slide-spdt-200ma-30v-pcb/dp/3358603?ost=eg1213)

### - 90dB 5V Active Buzzer Electromagnetic Beep Alarm
![](https://m.media-amazon.com/images/I/51gykWU7fFL._AC_SX522_.jpg)

This buzzer is the main sound device used by the controller to notify the competitor of the start of the timer. Alternatives could be used however this will require changes to the electronics.

[Order it here!](https://www.amazon.co.uk/sourcing-map-Active-Electronic-Electromagnetic/dp/B08MDQMT68/ref=sr_1_11?crid=3QJ2AG02UGFAZ&keywords=buzzer+active&qid=1651324716&sprefix=buzzer+active%2Caps%2C51&sr=8-11)

### - BOJACK Transistor 60v 0.8A 250MHZ
![](https://m.media-amazon.com/images/I/71H1jsZ8QIL._SX522_.jpg)

These transistors are used on the main board and are chosen for the specifications of the devices on the board.

[Order it here!](https://www.amazon.co.uk/BOJACK-2N2222-General-Purpose-Transistors/dp/B07T51C9ZC/ref=sr_1_9?keywords=npn+2n2222&qid=1651324907&sprefix=npn+%2Caps%2C57&sr=8-9)

### - HUAREW Resistor 1 ohm-1M Ohm Carbon Film
![](https://m.media-amazon.com/images/I/71QonYV2isL._SX522_.jpg)

> The resistor kit in the link provides an assortment, make sure you use the correct ones

These resistors are used on the main board and are chosen for the specifications of the devices on the board.

[Order it here!](https://www.amazon.co.uk/HUAREW-Values-Resistor-Resistors-Assortment/dp/B09NVDC3MY/ref=sr_1_2_sspa?keywords=1m+ohm+resistor&qid=1651327235&sprefix=1m+ohm%2Caps%2C56&sr=8-2-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFWUURRTEdTVTdLWEwmZW5jcnlwdGVkSWQ9QTA1NTc3MzkzRURJWTlQSkdROEg4JmVuY3J5cHRlZEFkSWQ9QTA3NjI1OTEzSE05S0o0TlYwVTFYJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==)

### - HALJIA 40 pin Female Header Connector
![](https://m.media-amazon.com/images/I/81ER2mc9T3L._AC_SX522_.jpg)

> Needs to be cut to size for the OLED display carefully

The female header connector is used as part of the connection to the OLED Display.

[Order it here!](https://www.amazon.co.uk/HALJIA-Header-Connector-2-54mm-StripWires/dp/B06WD34L1H/ref=sr_1_14?crid=6D6IIGKXKYL9&keywords=2.54+header&qid=1651325126&sprefix=2.54+header%2Caps%2C48&sr=8-14)

### - Arduino Nano ATmega328P
![](https://m.media-amazon.com/images/I/61OK3z0N3UL._AC_SX425_.jpg)

The main unit powering and driving the OLED and input/outputs of the controller.

[Order it here!](https://www.amazon.co.uk/Arduino-ATmega328P-Microcontroller-Electronics-Development/dp/B09LS3KP11/ref=sr_1_9?keywords=arduino%2Bnano&qid=1651325244&sprefix=arduino%2B%2Caps%2C60&sr=8-9&th=1)

### - 9V Battery Clip Connector PP3
![](https://m.media-amazon.com/images/I/614KE+Zwl4L._AC_SX679_.jpg)

> Needs a jst

The battery conduit for powering the controller. Alternatives can be used as long as they work for the same voltage specifications or similar to power the Arduino.

[Order it here!](https://www.amazon.co.uk/Battery-Connector-T-type-Plastic-Flying/dp/B08ZD7ZB8T/ref=sr_1_1_sspa?crid=16TRIQKI4S1O0&keywords=9v+battery+connector&qid=1651325554&sprefix=9v+battery+connector%2Caps%2C49&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyS0tEQkxGOTM2TU00JmVuY3J5cHRlZElkPUEwMjQ2ODMzWTUxM0g5RExZNFBUJmVuY3J5cHRlZEFkSWQ9QTA2OTUzNjMzMURYTFkwREpZMjQ0JndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==)

### - Gasea Cable Connectors Male and Female 2.54mm
![](https://m.media-amazon.com/images/I/51n1G1Ex9cL._AC_SX679_.jpg)

A set of cable connectors for devices not already connected to the PCB board.

[Order it here!](https://www.amazon.co.uk/Gasea-JST-XHP-Connector-Housing-Adapter/dp/B07MD7GD6T/ref=sr_1_9?keywords=jst%2Bconnectors%2B2%2Bpin&qid=1651325606&sprefix=jst%2Caps%2C66&sr=8-9&th=1)