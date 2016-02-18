The base station and lights share an ordering of channels to hop. They all hop at a fixed dwell period, and their clocks are synchronized by a countdown value sent in each packet.

To acquire synchronization, a light scans for the clearest channel and waits there until it receives a message addressed to it. This tells it the current index in the channel sequence. In addition, the countdown value in the message tells it the time left before it should hop to the next channel.

The light can then hop to the next channel every dwell period until it receives another message, at which point it compares its calculated hop time with the received countdown value and resynchronizes.