Although other setups may be possible, this article will describe how to set up a Raspberry Pi 2 Model B as the server/base station. It assumes the hardware has already been built.

1. First, install [Raspbian Lite](https://downloads.raspberrypi.org/raspbian_lite_latest) and load it onto the SD card. As of Feb. 2016, the current version is Jessie.
2. Boot into Raspbian and login as pi (password: raspberry). This can be done with a monitor and keyboard setup or headless if you prefer.
3. Run `sudo raspi-config` and select the following options:
    - Change user password to something other than "raspberry"
    - Expand the filesystem
    - Under "Advanced Options", enable SPI
4. Change the hostname, if desired. ([tutorial](http://www.howtogeek.com/167195/how-to-change-your-raspberry-pi-or-other-linux-devices-hostname/))
5. Run the following. The Pi must be connected to the internet.

        sudo apt-get update
        sudo apt-get upgrade
        sudo apt-get install git libboost-all-dev
        git clone https://github.com/SIGMusic/tonal-lightfield.git
        cd tonal-starfield
        git checkout rf
        cd src/manager
        mkdir bin

6. Install the RF24 library as described [here](http://tmrh20.github.io/RF24/RPi.html). Say "Y" to all the options except for git, which has already been installed.
7. Run `make -j 4` and wait for the project to compile without errors.
8. Run `sudo bin/manager` to start the server.