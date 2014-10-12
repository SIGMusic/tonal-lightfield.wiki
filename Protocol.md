Baud rate of bluetooth COM port must be 57000!

# Message format
## Header
ASCII encoded "SIGMUS"
* 0x53, 0x49, 0x47, 0x4D, 0x55, 0x53

## Data
First byte: channel number
* Each light listens on its channel, set by DIP switch on the back
* All lights listen on channel 255

Next 3 bytes: Red, Green, Blue values

## Checksum
Last byte: 8-bit sum of data bytes
