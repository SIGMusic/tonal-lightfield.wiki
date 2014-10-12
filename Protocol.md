Baud rate of bluetooth COM port must be 57000!

Packets are sent out as fast as possible, iterating over the array of channels. At 57 kbaud and 32 lights, this should result in about 20 fps.

# Message format

0x53 | 0x49 | 0x47 | 0x4D | 0x55 | 0x53 | channel | red | green | blue | checksum
-----|------|------|------|------|------|---------|-----|-------|------|----------

## Header
ASCII encoded "SIGMUS"
* 0x53, 0x49, 0x47, 0x4D, 0x55, 0x53
* If the header is invalid, the packet is ignored

## Data
First byte: channel number
* Each light listens on its channel, set by DIP switch on the back
* All lights listen on channel 255

Next 3 bytes: Red, Green, Blue values

## Checksum
Last byte: 8-bit sum of data bytes
* If the checksum is invalid, the packet is ignored