Before beginning with the installation of the main controller, we need to ensure all the parts required have been ordered. You will require a basic electronics screwdriver kit and a soldering kit to perform most of the installation of both the controller and the stop plate unit.

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-42-scaled.jpg)

Whilst you are waiting for these parts to be delivered, you have the opportunity to print the front and back controller plates (including the buttons). We recommend printing with a 0.4mm nozzle using PETG filament. We also recommend printing with an infill percentage of 25, and print to 3 wall lines at the very least. When printing the buttons, it is possible to change the filament mid print to colour in the text (you may also use software to do so if you have a multi nozzle printer). Ensure the buttons can be placed in the face plate with ease and do not fall out the front.

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-47-scaled.jpg)

For the two screw placements, we recommend using M3 brass inserts (alongside appropriate length screws). One way we have installed the brass inserts is to melt them into the printed face plate by heating them up and pressing them in with a soldering iron.

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-44-scaled.jpg)

The PCB board will need to have all the parts soldered properly in place. Make sure you solder the electronics on the side of the PCB with the silk screen outline (this has been printed on the board to avoid previous mishaps), if that seems confusing, please use the images provided as a reference. We recommend you trim the female 2.54mm headers to fit the Arduino Nano Pins and solder in place. 

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-32-scaled.jpg)

Once the Arduino Nano headers are soldered in, the rest of the board electronics can be soldered in place. Use the provided images as reference to the positioning and orientation for each part. Make sure that soldered parts do not bridge or create new connections on the board. The OLED screen does not require headers and is soldered directly to the board as illustrated.

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-41-scaled.jpg)

Trim the wires for the battery connector to approximately 30mm and strip the ends. Crimp a 2 pin female JST connector to the end to be later connected to the board when fully assembled.

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-34-scaled.jpg)

Flash the Arduino Nano following the instructions provided within the latest firmware release using a computer. Please note, the Arduino Nano must only be powered by either the 9V connector through the PCB board or the USB provided. 

`Avoid connecting the USB to the Nano whilst the board is powered via the 9V connector to avoid damage.`

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-35-scaled.jpg)

There is only one way in which the Arduino Nano must be placed on the headers. The USB side of the Arduino Nano must be adjacent to the RJ45 connector. If it is placed incorrectly, the buzzer will sound when powered and the OLED will not display. 

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-61-scaled.jpg)

Place the PCB board inside the face plate with the controller buttons already in place. The board should not be tight in the housing as the buttons must be able to move freely to operate the buttons on the PCB board. Once placed, attach the 9V connector to the board and install a 9V battery and place as shown in the image.

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-63-scaled.jpg)

Close the butt plate over the face plate and screw in the M3 screws to close the board. When switching on the power switch. The OLED should momentarily turn on and present a splash screen. Be aware that the controller will randomly record hits if not connected to the stop plate unit via the RJ45 connector.

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-76-scaled.jpg)

Now that you are finished, enjoy some cheesecake, drink some beer and pat yourself on the back for a job well done!

![](https://www.barney-mcgrew.com/wp-content/uploads/2022/05/BMG-Stop-Plate-74-scaled.jpg)