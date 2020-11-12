# 1. Insert SD card

* First and foremost we must insert our SD card in the laptop, dongle or card reader.

* Next we will format the card*.

**!!** _Formatting erases all data from the card_. **!!**

*And if you don't know how to do it, follow the steps from [here](https://www.wikihow.com/Format-an-SD-Card).

# 2. Flash OS
The operation of writing the `operating system `(OS) on a `SD` (Secure Digital) card is called `flashing` or `burning the image`.

The OS is downloaded as an _iso_ (image of operating system), but it's not mandatory to do it so.

People dread about this, the same way people dread the installing of Windows on a PC (personal computer), but we are not regular folks and there is nothing to fear, when having the right tools we will complete this in a _jiffy_.


I will talk about 2 options although I'm positive there are others.

Both are pretty simple to use and on a personal level I would definitely go for the first one.
* `Raspberry Pi Imager`
* `Balena Etcher`



## Raspberry Pi Imager
1. Download executable

Depending on the operating system you're using chose one of the 3 from this downloads page: [Raspberry Software](https://www.raspberrypi.org/software/).

Or simply run: `sudo apt install rpi-imager` (on Mac or Linux)

<img src="http://drive.google.com/uc?export=view&id=1cpUXIim5ILVrG7jvvgcm_nJ8Dx4y0PO-" width="500" height="260" alt="RaspberryImagerDrive">

2. Open the app and choose your desired OS to flash - `Download Ubuntu Server 20.04`
3. Chose SD card
4. Write

***

                                                       **Congrats, you're done!**


***

## Balena Etcher

1. Download ios


Navigate to the [Ubuntu Download](https://ubuntu.com/download/raspberry-pi) for Raspberry Pis.

We have a Raspberry Pi Model B that has a processor on 64-bit, so naturally we will download that type of .iso, the Ubuntu Server 20.04.1 LTS.

<img src="http://drive.google.com/uc?export=view&id=18ACLDNJA-ZWPzYI8Yfz1eA35mDkPaxnG" width="900" height="350" alt="DownloadUbuntuDrive">

Naturally we can also close to download the Ubuntu Desktop 20.10 and install it. But that is not what we're trying to achieve and in order to smoothen our desktop experience we will use another program (Desktopify), about which I'll talk about later.

2. Download executable

Navigate to the [Balena Etcher](https://www.balena.io/etcher/) site and choose your installer depending once again on your operating system

<img src="http://drive.google.com/uc?export=view&id=1qHEeFciz9lV82sdmij_6g700I1JXDqJV" width="280" height="220" alt="RaspberryImagerDrive">

3. Flash the .ios 

    A. Open Balena

    B. Flash from file <-- select the Ubuntu image we just downloaded

    C. Select target <-- select the SD we just formated

    D. Flash

<img src="http://drive.google.com/uc?export=view&id=1cfcRrV0UlKMIcvADGFvuB8PZOAcUDwQj" width="1000" height="500" alt="RaspberryImagerDrive">


***

                                                       **Congrats, you're done!**

***
