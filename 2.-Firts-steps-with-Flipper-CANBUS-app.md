# Install Firmware
The used Firmware on the Flipper is the unleashed version (Tested on unlshd-71e), you can find [here](https://github.com/DarkFlippers/unleashed-firmware/releases) all the releases and can update your flipper zero device with the web updater of every version.

If you want the tested version here is the [link](https://lab.flipper.net/?url=https://unleashedflip.com/fw_extra_apps/flipper-z-f7-update-unlshd-071e.tgz&channel=release-cfw&version=unlshd-071e) where you can install on your flipper zero device, you only need to connect, choose the port and clic on "Install". It will take a few minutes to be installed.

<p align="center">
<img width="600" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/214b6515-e378-4046-82b0-3a7c0f9c066f">
</p>

# Install App
First install on your computer the QFlipper app on your computer, you can find it  [here](https://flipperzero.one/update) download and install. Then go to the CANBUS APP repository, select the release version, and download the .fap file.

[Comming Soon ...] [Need the release]

# How to sniffing a CANBUS Network
To sniffing a CANBUS network you need to select the "Sniffing" option on the Menu.
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/1606aceb-2ad5-4404-99a7-68dd1ad0a963">
</p>

If the Flipper CANBUS addon is not connected, the following screen will appear.
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/97d3cab2-69a1-4158-b1b0-fe30644a9348">
</p>

If the Flipper CANBUS addon is connected you will watch a menu with the address(in hexadecimal format) of every node in the CANBUS network (If the device is not connected to the CANBUS network, you will se an empty menu and only can watch the header).
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/6ba66637-fac8-4874-bbc5-d9f2f7f3537f">
</p>

Then you can enter at any address and watch the data is sending that node. You can see the address, the data lenght, and every byte is sending by the node, it is diveded with square brackets with it respective value in hexadecimal format ( [Byte Number]: XX value ). At the last comes the delay time of the message.
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/72a87568-e9dc-473c-ac43-27ccc67b692e">
</p>

# How to save Logs
## Save Logs
First select the settings option on the Main Menu and then go to the last option "Save LOGS?". You could choose between "No save","Save All" or "Only Address". 

<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/a5ca7b9d-41b6-4a23-932a-75b20c633422">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/584db1f8-e7fd-429f-b504-e8d5b345a110">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/a7cff86f-b95d-49d5-bfe7-bd6797ab922a">
</p>

* The No Save option works only to not save any data.
* The Save All option works to save all data is sending through the CANBUS network
* The Only Address option works to save only the data is sending for one node in the CANBUS network.

### Save All Data
To save all data you must choose the "Save All" option in the settings menu, then return to the Main Menu and select the "Sniffing" option. When you enter to the "Sniffing" option the data starts to save in a Log file with the following name "Log_N" (N represent the number of log is saved).


### Save Only One Address
To save only the data of specific address, you must choose the "Only Address" option on the settings menu, do the same process of select the "Sniffing" option on the main menu, now you need to choose one address to start saving the data, then it will be saved in a Log file with the name of "L_address_dd_mm_yyyy_N". Address is the direction you sniffed, "dd" represents the day, "mm" represents the mounth, "yyyy" represents the year and "N" represents the number of file you sniffed in that address. 

## Open Logs
To Open the logs are saved, on main menu you must choose the "Open LOGS" option. You will see all the files are saved with CANBUS data.
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/aa1c60d1-bc64-45c6-8c5f-fe0ddb4931a2">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/24bfb328-2de9-4053-af35-34be8a22e67b">
</p>

To watch the data select the file you look for, if you want to see all the data of CANBUS network select the files with name "Log_N".
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/cf9ebb61-e624-465d-9695-73bcc3e9cc7c">
</p>

If you want to see the data of specific address, look for a file with the name "L_address_dd_mm_yyyy_N".
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/ce3aed2e-2699-45f2-b5d5-2e07948a004f)">
</p>
 
# How to built a package manually en send it
In the Main menu you must select the "Sender" option and you will have the following screen.

<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/d688d15d-0361-404e-a1d4-c448ba26fd55">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/f4b2c00a-6c6c-4359-a739-a4123257e8cc">
</p>

Here you have the next options: 
* SEND MESSAGE (You send the message with this option)
* Choose Id (Here you can replicate an address with it data from a CANBUS network)
* Id (Displays the ID)
* DLC (The number of bytes will be sent)
* Request (Displays if the message will be a remote requested)
* CLIC TO SET DATA (Set all Data)
* Byte[N] (Set an specific byte)

## Choose Id
When you select the option Choose Id, if you haven't already sniffed the next screen will be displayed.
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/5e9b2678-f21f-402e-bf7b-7f4280dccd78">
</p>
If you have already sniffed the network, the address in the network will be display and you can select one and replicate it data.
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/58199020-8c2e-4fc7-b21e-945fc4c283f0">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/3be2ddce-5c30-4762-95bc-e9b4b0ccfb00">
</p>

## Set Id
If you want to change the id, select the "Id" option and can write it in hex format and it will be set.
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/4b98c33a-6efd-4740-a2ec-296216000597">

<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/eb627dae-94f3-4121-b131-04c5bf461457">

<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/37503052-a7a9-43c4-bf60-04ad7d47aa2e">
</p>

## Set data lenght code and remote request
The quantity of bytes are set in the "DLC" option, if you want to increment press right button and to decrement press left button. (The maximum number is eight).
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/964ec371-8f80-4841-a000-b3ff618c830e">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/22afd675-5db0-4fbf-a2d2-2dfe9e0dc0af">
</p>

To set the message as a remote request, select the "Request" option and you can configure as 0 or 1. 
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/5207df6c-bdb9-4421-90c4-6dab4e03f59d">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/78fda668-32a6-4b91-a78f-4a736b1392bc">
</p>

## Set data
If you want to set the bytes, you can do it by two ways. With the option "CLIC TO SET DATA" you can modify all the bytes or with one of the options of "Byte[n]" to modify only one byte of the data.

<p align="center">With the "CLIC TO SET DATA" option</p>
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/7533f1c2-c322-4d1a-a210-4e007ac6a6a6">

<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/2b5aff06-7261-4d37-9b02-b7dc591f36de">

<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/fc4861a4-b539-486a-868f-13522a73cb86">
</p>

<p align="center">With the "Byte[n]"</p>
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/fc4861a4-b539-486a-868f-13522a73cb86">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/44d5644b-979a-4780-ab31-e94409e6d9a6">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/1230f779-0b78-42f7-bbde-19be4cdfb3de">
</p>

## Send the message
When you send a message you can have three posibilities, the message was sent okay, the message was sent wrong or device not connected (You must connect the Flipper CANBUS addon).
<p align="center">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/08a7fd01-bede-4808-b655-0b9f87445a9d">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/9e4ce3cc-2b42-4c16-9654-517d3c420a03">
<img width="300" src="https://github.com/ElectronicCats/flipper-MCP2515-CANBUS/assets/159488665/4faa7baa-05bc-491d-a840-c297096d3333">
</p>

