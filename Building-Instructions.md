# Hardware
## Bluetooth
1. Buy all the materials listed at [Hardware](Hardware)
2. With the FTDI cable, connect the JY-MCU module to a laptop.
  1. Black -> GND
  2. Red -> VCC
    1. Note that VCC and GND are in reverse order on the FTDI, so you can't simply plug the FTDI straight into the JY-MCU headers
  3. Orange -> Rx
  4. Yellow -> Tx
3. Using a serial monitor at 9600/8N1 with no line endings, send the following (in order). Newlines will cause the commands to fail.
  1. `AT+NAMELightXX` where `XX` is the identifier of the light (e.g. `01`)
    1. This sets the name of the Bluetooth module that is displayed when searching for devices
    2. Must be unique to each Bluetooth module
  2. `AT+BAUD5` to set the baud rate to 19200

## Arduino
1. Solder right-angle headers onto the 6 pins at the front and straight headers onto the side pins
2. With the FTDI cable, connect the Arduino Pro Mini to a laptop.
3. Using the Arduino IDE, upload the file [receiver/receiver.ino](../blob/master/receiver/receiver.ino)
  1. Make sure the selected device is "Arduino Pro or Pro Mini (5V, 16MHz) w/ ATmega328"
4. Disconnect the FTDI cable. Connect the JY-MCU module to the following FTDI headers on the Arduino:
  1. GND (Black) -> GND
  2. VCC -> VCC
    1. Note that VCC and GND are in reverse order on the Arduino, so you can't simply plug the Arduino straight into the JY-MCU headers
  3. Tx -> Rx
  4. Rx -> Tx

## Amplifier circuit
TODO

# Software
TODO