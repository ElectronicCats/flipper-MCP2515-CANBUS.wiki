**Welcome to the Flipper MCP2515 CAN Bus app wiki!**

This app allows you to interact with a CAN Bus network. You can read messages that are transmitted, watch bytes from every node in the network, and catch any message/package to then resend it or send other data to the same address. Making the app a nice tool for analysis, error detection and peripherals control in a CAN Bus network.



This wiki will focus on the Flipper App, if you want to learn more about the board itself visit [**Flipper Add-On: CAN Bus**](https://github.com/ElectronicCats/flipper-shields/wiki)

<div align="center">
 <a href="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/wiki/1.-Understanding-Flipper-CAN-Bus-app">
  Next page ->
 </a>
</div>


## Requirements
* Electronic Cats Flipper addon "FLIPPER SHIELD CANBUS"
* Unleashed Firmware installed on Flipper (Tested on unlshd-071e)

## Menu’s description
### Main Menu
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/8ee7d2ef-7276-45bb-a9f5-86fded39d2ff">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/c2a29a1e-4f80-4780-b398-cc937bf3e912">
</p>

* Sniffing(Watch data traveling through a CANBUS network)
* Sender (Send a packet of data through a CANBUS network)
* Read LOG (Open and read a previous sniffing sesion stored in the SD)
* Settings (Change general configuration)
* About (See general information of the plugin)

### Sniffing
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/2ea09a81-9b8e-4c3f-b34b-5ea9d1ed421e">
</p>

* Here appears the id's of the CANBUS network
### Sender
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/8594e91f-a741-44d7-8b74-fae5a0654cfa">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/93c5cb57-690c-46a2-8a42-9a6f3da472b9">
</p>

* SEND MESSAGE (Send the packet of message)
* Choose Id (Choose any previously Id from the CANBUS network)
* Id (Here will watch the value of the I'd)
* DLC (Select the data length of the message)
* Request (To request information from other node)
* CLIC TO SET DATA (Set the data of the message)
* Byte [n] (Set the data of the Byte)
### Read LOG
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/df0ba1a9-92c9-4cc9-abbe-6540ac7898a7">
</p>

* Log Files (Can see the saved log files during a sniffing).

### Settings
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/9730b956-6d2f-4d7b-90e4-09d8c162c32f">
</p>

* Bitrate (Set the bitrate of the transmition)
* Clock (Is not configurable, it shows the clock frequency of work)
* Save LOGS? (Set if save or not the data on file LOGS)