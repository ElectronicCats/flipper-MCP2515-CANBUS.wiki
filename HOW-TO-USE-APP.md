# Install Firmware
The used Firmware on the Flipper is the unleashed version (Tested on unlshd-71e), you can find [here](https://github.com/DarkFlippers/unleashed-firmware/releases) all the releases and can update your flipper zero device with the web updater of every version.

If you want the tested version here is the [link](https://lab.flipper.net/?url=https://unleashedflip.com/fw_extra_apps/flipper-z-f7-update-unlshd-071e.tgz&channel=release-cfw&version=unlshd-071e) where you can install on your flipper zero device, you only need to connect, choose the port and clic on "Install". It will take a few minutes to be installed.

<p align="center">
<img width="600" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/214b6515-e378-4046-82b0-3a7c0f9c066f">
</p>

# Install App
First install on your computer the QFlipper app on your computer, you can find it  [here](https://flipperzero.one/update) download and install. Then go to the CANBUS APP repository, select the release version, and download the .fap file.


# How to sniffing a CANBUS Network
To sniff a CANBUS network you need to select the Sniffer option on the Menu.

If the Flipper CANBUS addon is not connected, the following screen will appear.

If the Flipper CANBUS addon is connected you will watch a menu with the address(in hexadecimal format) of every node in the CANBUS network (If the device is not connected to the CANBUS network, you will se an empty menu and only can watch the header).

Then you can enter at any address and watch the data is sending that node. You can see the address, the data lenght, and every byte is sending by the node is diveded with square brackets with it respective value in hexadecimal format ( [Byte Number]: XX value ). At the last comes the delay time of the message.

# How to save Logs
# How to built a package manually en send it