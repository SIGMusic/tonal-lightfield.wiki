Although other setups may be possible, this article will describe how to set up a Raspberry Pi 2 Model B as the server/base station. It assumes the hardware has already been built.

1. First, install [Raspbian Lite](https://downloads.raspberrypi.org/raspbian_lite_latest) and load it onto the SD card.
2. Boot into Raspbian and login as pi (password: raspberry). This can be done with a monitor and keyboard setup or headless if you prefer.
3. Run `sudo raspi-config` and select the following options:
    - Expand the filesystem
    - Under "Advanced Options", enable SPI
4. Coming soon...