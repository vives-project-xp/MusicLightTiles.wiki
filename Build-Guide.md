## Contents

1. [About](#about)
2. [Hardware](#hardware)
    1. [Components](#components)
    2. [Electrical diagram](#electrical-diagram)
    3. [Needed tools](#needed-tools)
    4. [How to build](#how-to-build)
3. [Firmware](#firmware)
    1. [Prerequisites](#prerequisites)
    2. [Configuration](#configuration)
    3. [Deployment](#deployment)
4. [Server](#server)
    1. [Prerequisites](#prerequisites-1)
    2. [Configuration](#configuration-1)
    3. [Deployment](#deployment-1)
5. [Scripts](#scripts)
    1. [Prerequisites](#prerequisites-2)
    2. [Configuration](#configuration-2)
    3. [Running the script](#running-the-script)
6. [F.A.Q.](#faq)
    1. [Firmware](#firmware-1)
    2. [Server](#server-1)

## About

This document will guide you through the process of building the MusicLightTiles project.
This includes building the hardware, flashing the firmware and deploying the server.

First, you will need to clone this repository to your local machine.
You can do this by running the following command in your terminal:

```bash
git clone https://github.com/vives-project-xp/MusicLightTiles.git
```

After you have cloned the repository, you can go to the hardware section to learn what components you will need and how to build the hardware.

## Hardware

The hardware is the physical part of the MusicLightTiles project.
It consists of everything physical, including the ESP32, the LEDs, the speaker, the enclosure, etc.

### Components

The following components are needed to build 1 tile:

| Part | Quantity | Unit price | Link | Remarks |
| ---- | -------- | ----- | ---- | ------- |
| ESP32 | 1 | €7,44 | [Mouser](https://www.mouser.be/ProductDetail/Espressif-Systems/ESP32-C3-DevKitC-02?qs=stqOd1AaK7%2F1Q62ysr4CMA%3D%3D&_gl=1*1in80jf*_ga*ODM4MDUyNDAxLjE2OTYyNzI2NDU.*_ga_15W4STQT4T*MTY5NjI3MjY0NS4xLjAuMTY5NjI3MjY0NS42MC4wLjA.) | None |
| DC DC Step Down | 1 | €3,99 | [Az-Delivery](https://www.az-delivery.de/nl/products/lm2596s-dc-dc-step-down-modul-1?variant=12228728291424) | None |
| Media player | 1 | €5,99 | [Az-Delivery](https://www.az-delivery.de/nl/products/mp3-player-modul?variant=8198615662688) | None |
| Speaker (2 set) | 1 | €6,99 | [Az-Delivery](https://www.az-delivery.de/nl/products/2-stuck-dfplayer-mini-3-watt-8-ohm-mini-lautsprecher-mit-jst-ph2-0-mm-pin-schnittstelle-fur-arduino-raspberry-pi-und-elektronische-diy-projekte-inklusive-e-book?variant=39441379098720) | Only 1 speaker is needed, but the set contains 2. |
| Micro SD card 8gb | 1 | €4,79 | [Amazon.com.be](https://www.amazon.com.be/-/nl/Intenso-3413450-Micro-SDHC-geheugenkaart-GB-klasse/dp/B008RDCCFS/ref=sr_1_3?crid=32IRLW4WPV8D7&keywords=micro%2Bsd%2B4gb&qid=1695657846&s=electronics&sprefix=micro%2Bsd%2B4gb%2Celectronics%2C78&sr=1-3&th=1) | None |
| Aluminium tape | 1 | €8,53 | [Amazon.com.be](https://www.amazon.com.be/-/nl/GOCABLETIES-aluminiumfolie-isolatietape-HVAC-reparatie-afdichting/dp/B07KQDQHC9/ref=sr_1_11?crid=3KMIFELKZP5V4&keywords=aluminium%2Btape&qid=1695657415&sprefix=alumi%2Caps%2C78&sr=8-11&th=1) | 10m is way more than needed. |
| Seal strip D-profile | 1 | €9,99 | [Amazon.com.be](https://www.amazon.com.be/-/nl/Youshares-afdichtband-viltapparaat-geluidsisolerend-weerbestendig/dp/B081C5VYXF/ref=sr_1_5?crid=W4W0U74CBUXH&keywords=tochtstrip&qid=1695657255&sprefix=toch%2Caps%2C94&sr=8-5&th=1) | 6m is way more than needed. |
| Ledstrip ws2 24v | 1 | €13,13 | [AliExpress.com](https://nl.aliexpress.com/item/1005004794429155.html) | Only 1,6m is needed, price is for 1,6m we had left in stock. |
| Power supply 24v 2,5A | 1 | €17,98 | [Amazon.com.be](https://www.amazon.com.be/-/en/60W-24V-2-5A-Transformer-Domestic/dp/B09MLXJRSD/ref=asc_df_B09MLXJRSD/?tag=begogshpadde-21&linkCode=df0&hvadid=633358485767&hvpos=&hvnetw=g&hvrand=15971454661755691569&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=1001259&hvtargid=pla-1634660634644&gclid=Cj0KCQjw1OmoBhDXARIsAAAYGSEFFKb5p_yiZAp_4wqujS6xvnfbEZiiOYyZoOnIFQSCY3PifqHPTPIaAhvhEALw_wcB&th=1) | None |
| PolyCarbonate plate 380 x 380 x 10mm | 1 | ~€20,00 | - | Try to find a local store that sells this. |
| 3d printed parts (about 2 kg of filament) | 1 | 40,99 | [Amazon.com.be](https://www.amazon.com.be/-/en/PLA-Filament-Dimensional-Accuracy-Printing/dp/B09Q5YWLN1/ref=sr_1_5?crid=1HRKS92JZYUSQ&keywords=esun&qid=1702753505&sprefix=esun%2Caps%2C72&sr=8-5&th=1) | None |

Total cost for 1 tile: ~€140,00

Some parts where not placed in the table because they were already in stock:

- Nuts and bolts (M4)
- Wires
- Wooden board (for the base, 400 x 400 x 12 mm)
- Barrel jack (female)
- On/Off switch
- Mode switch
- Diodes (1N4148)
- Pullup resistor (10k Ohm)

This cost can be reduced by buying some parts in bulk.

### Electrical diagram

[[https://github.com/vives-project-xp/MusicLightTiles/blob/main/img/electrical_diagram_v1.5.png|alt=Electrical diagram]]

### Needed tools

The following tools are needed to build a tile:

- Soldering iron
- Solder
- Heat shrink (optional)
- Wire stripper
- Screwdriver
- Drill
- Drill bits (wood and metal)
- Hot glue gun
- Hot glue sticks
- 3d printer

### How to build

Here is a step by step guide on how to build a tile (hardware only):

1. Print the 3d models.
2. Clean the 3d models.
3. Solder the components to each other (see electrical diagram, everything except the ledstrip, aluminium tape and everything that comes before the dc-dc step down).
4. Place the components in the insert (3d print).
5. Lay all the base parts on the wooden board and mark the holes, also mark the big square in the middle (this is where the insert will go).
6. Drill the holes in the wooden board.
7. Cut the seal strip to size and place it in the base parts.
8. Cut the aluminium tape to size and place it in the base parts.
9. Place the base parts on the wooden board (except 1, so you still have access to the cablechannel), make sure to add the nuts so you can screw the insert to the base parts later.
10. Add the barrel jack and on/off switch base part and solder the wires to the components.
11. Solder the wires to the ledstrip.
12. Carefully connect the wires to the aluminium tape and hot glue the connection (because soldering to the aluminium tape is not possible).
13. Place the last base part on the wooden board.
14. Screw the base parts to the wooden board.
15. Screw the insert to the base parts.
16. Paste the ledstrip to the base parts.
18. Cut the aluminium tape to size and place it on the underside of the poly carbonate plate.
19. Add the cover to the insert.
20. Place the poly carbonate plate on top of the base (on the seal strip).

You should now have a working tile (hardware only).

## Firmware

The firmware is the software that runs on the hardware.
It is responsible for controlling the LEDs, playing sounds, detecting presence, etc.

### Prerequisites

The firmware is programmed using [PlatformIO](https://platformio.org/) in [Visual Studio Code](https://code.visualstudio.com/).  
You can find instructions on how to install these tools by following the links above, starting with the installation of Visual Studio Code.  

After you have installed the tools, you will need to open the project in Visual Studio Code.  
If you haven't cloned the repository yet, you can follow the instruction in the [About](#about) section.  

To open the project in Visual Studio Code, start Visual Studio Code and open the PlatformIO tab (the alien icon on the left).  
In the PlatformIO tab, click the `Pick a folder` button under `Project Tasks`.  
Now select the `Firmware` folder of the repository. 

You should now see the firmware files in the explorer on the left.  
If you don't see the explorer, you can open it by clicking the `Explorer` button on the left.  

You can now go to the next section to learn how to configure the firmware.  

### Configuration

After you have opened the project in Visual Studio Code, you will need to configure the firmware.
To do this, copy the `src/secret-copy.h` file to `src/secret.h`.

In this new file, you will need to change the following values:

- `ssid`: The name of the WiFi network you want to connect to.
- `password`: The password of the WiFi network you want to connect to.

If you intend to use the [MQTT](https://github.com/vives-project-xp/MusicLightTiles?tab=readme-ov-file#mqtt-mode) mode, you will also need to change the following values:

- `mqtt_server`: The IP address or hostname of the MQTT server.
- `mqtt_port`: The port of the MQTT server.
- `mqtt_user`: The username to use when connecting to the MQTT server.
- `mqtt_password`: The password to use when connecting to the MQTT server.
- `root_topic`: The root topic to use when publishing and subscribing to MQTT topics.

If you filled in all the values, you can go to the next section to learn how to build the firmware.

### Deployment

To build the firmware, you should click the `Build` button in the PlatformIO tab under `Project Tasks`.  
If everything went well, you should now see `SUCCESS` in the terminal at the bottom of the screen.  

To upload the firmware to the ESP32, you should first connect the ESP32 to your computer using a USB cable.  
Then, you should click the `Upload` button in the PlatformIO tab under `Project Tasks`.  
If everything went well, you should now see `SUCCESS` in the terminal at the bottom of the screen.  

You should now be able to use the ESP32 in the tile.

Next, you will need to place the music/sound files on the microSD card.  
To do this, navigate to the `sounds` folder of the repository.  
Now add a new folder with the name `mp3` to the microSD card.  
Finally, copy over all the music/sound files to the `mp3` folder on the microSD card.  
Make sure you do this one by one in order, as the mp3-player will look at the order in which the files where added to the microSD card.  
You can now place the microSD card in mp3-player.  

This concludes the firmware section of the build guide.
You may now go to the next section to learn how to deploy the server.

## Server

> [!NOTE]
> If you only want to use the tiles in DEMO mode, you can skip this section.  
> More info about the different modes can be found [here](https://github.com/vives-project-xp/MusicLightTiles?tab=readme-ov-file#modes).  

> [!IMPORTANT]
> This project only has a backend api for the moment, as the frontend is still in development.  
> This means that you will need to use the backend api to communicate with the tiles in MQTT mode.  
> More info about the backend api can be found [here](https://github.com/vives-project-xp/MusicLightTiles/wiki/Api).  

The server is the backend for the MusicLightTiles project.  
It is responsible for handling api requests, communicating with the tiles (using MQTT) and handling commands from [Project Master](https://github.com/vives-project-xp/ProjectMaster).

### Prerequisites

The server is deployed using [Docker](https://www.docker.com/).  
To install Docker, you can follow the instructions on the [Docker website](https://docs.docker.com/get-docker/).  

After you installed Docker, you can navigate to the `server` folder of the repository.  
If you haven't cloned the repository yet, you can follow the instruction in the [About](#about) section.

You can now go to the next section to learn how to configure the server.  

### Configuration

After you have navigated to the `server` folder, you will need to configure the server.  
To do this, copy the `copy.env` file to `.env` and fill in the values as follows:

- `MQTT_SERVER`: The IP address or hostname of the MQTT server.
- `MQTT_PORT`: The port of the MQTT server.
- `MQTT_USER`: The username to use when connecting to the MQTT server. ()
- `MQTT_PASSWORD`: The password to use when connecting to the MQTT server.
- `MQTT_ROOT_TOPIC`: The root topic the tiles use when publishing and subscribing to MQTT topics.

If you filled in all the values, you can go to the next section to learn how to deploy the server.

### Deployment

If you have installed Docker and configured the server, you can now deploy the server.  
To do this, run the following command in your terminal:  

```bash
docker compose up
```

If everything went well, you should now see the server running in the terminal.  
You should now be able to access the backend api by going to [http://localhost:3000](http://localhost:3000).  
If you are not working on the machine that is running the server, you will need to replace `localhost` with the IP address or hostname of the machine.

For more information about the backend api, you can go to the [API](https://github.com/vives-project-xp/MusicLightTiles/wiki/Api) section of the wiki.

This concludes the server section of the build guide.
You should now have a working MusicLightTiles project.
If you have any questions, look at the [F.A.Q.](#faq) section below, or ask your question in the [Discussions](https://github.com/vives-project-xp/MusicLightTiles/discussions) section of the repository.

## Scripts

> [!NOTE]
> If you only want to use the tiles in DEMO mode, you can skip this section.  
> More info about the different modes can be found [here](https://github.com/vives-project-xp/MusicLightTiles?tab=readme-ov-file#modes).  

There is a test script in the `scripts` folder of the repository.
This script can be used to test a tile in MQTT mode and look if it is working correctly.

### Prerequisites

This script is written in [Python](https://www.python.org/).
You can find instructions on how to install Python by following the link above.

After you have installed Python, you will need to install the needed libraries from the `requirements.txt` file.
To do this, run the following command in your terminal:

```bash
pip install -r requirements.txt
```

### Configuration

After you have installed the needed libraries, you will need to configure the script.
To do this, copy the `copy.env` file to `.env` and fill in the values as follows:

- `MQTT_HOST`: The IP address or hostname of the MQTT broker.
- `MQTT_PORT`: The port of the MQTT broker.
- `MQTT_USER`: The username to use when connecting to the MQTT broker.
- `MQTT_PASSWORD`: The password to use when connecting to the MQTT broker.
- `MQTT_BASE_TOPIC`: The base topic the tiles use when publishing and subscribing to MQTT topics, should be the same as what you configured for the tiles.

If you filled in all the values, you can go to the next section to learn how to run the script.

### Running the script

If you have installed Python and configured the script, you can now run the script.
To do this, run the following command in your terminal:

```bash
python scripts/test.py
```

If everything went well, you should now see the script running in the terminal.
You can now follow the instructions in the terminal to test the tile.

After the test is finished, you can see the results in the terminal.

## F.A.Q.

This section contains frequently asked questions about the project.
If you have a question that is not answered here, you can ask it in the [Discussions](https://github.com/vives-project-xp/MusicLightTiles/discussions) section of the repository.

### Firmware

#### How can I add more sounds/songs?

To add more sounds/songs, you will need to add them to the `mp3` folder on the microSD card with a filename in the format `xxxx.mp3`, where `xxxx` is a number between 0000 and 9999 following the previous song's number.  
For example, if the last song is `0003.mp3`, the next song should be `0004.mp3`.  
Make sure you do this one by one in order, as the mp3-player will look at the order in which the files where added to the microSD card.  
If you want to insert a song between two existing songs, you will need to rename all the songs after the new song, and add them back again in the correct order.  

Then, you will need to add the name of the song to the end of the `songs` array in the `src/main.cpp` file (if you add multiple songs, make sure to add them in the same order as the filenames).  

More information about the mp3-player can be found [here](https://github.com/vives-project-xp/MusicLightTiles/blob/main/docs/Datasheets/MP3_Player.pdf).  

Finally, you will need to rebuild and upload the firmware to the ESP32, as explained in the [Deployment](#deployment) section.  

#### How can I configure/change DEMO mode?

To configure DEMO mode, you will need to edit the `demo_setup` function in the `src/main.cpp` file.  
Values you can change are:

- `sound`: The sound to play in DEMO mode. (Can be found in the `sounds` variable at the top of the file.)
- `volume`: The volume to play the sound at. (Can be a value between 0 and 30, where 0 is 0% and 30 is 100%.)
- `audio_loop`: Whether or not to loop the sound. (Can be `true` or `false`.)
- `brightness`: The brightness of the LEDs. (Can be a value between 0 and 255, where 0 is 0% and 255 is 100%.)

To change the color of the LEDs, you will need to edit the `demo_loop` function in the `src/main.cpp` file.  

If you want to change the color of the LEDs when someone is standing on the tile, you will need to change the following code:
```cpp
  //... other code
  if (presence) {
    // Fill all pixels with the color green
    for (int i = 0; i < amount_of_pixels; i++) {
      pixels[i].red = 0; // Change this value to change the amount of red in the color
      pixels[i].green = 255; // Change this value to change the amount of green in the color
      pixels[i].blue = 0; // Change this value to change the amount of blue in the color
      pixels[i].white = 0; // Change this value to change the amount of white in the color
    }
  }
  //... other code
```

If you want to change the color of the LEDs when no one is standing on the tile, you will need to change the following code:
```cpp
  //... other code
  else {
    // Fill all pixels with the color green
    for (int i = 0; i < amount_of_pixels; i++) {
      pixels[i].red = 255; // Change this value to change the amount of red in the color
      pixels[i].green = 0; // Change this value to change the amount of green in the color
      pixels[i].blue = 0; // Change this value to change the amount of blue in the color
      pixels[i].white = 0; // Change this value to change the amount of white in the color
    }
  }
  //... other code
```

Finally, you will need to rebuild and upload the firmware to the ESP32, as explained in the [Deployment](#deployment) section. 

#### How can I control the tile using MQTT?

To control the tile using MQTT, you will need to place the tile in MQTT mode.  
To do this, switch the mode switch to `ON` and restart the tile or reboot the ESP32.  

After you have placed the tile in MQTT mode, you can control the tile using its MQTT topics.  
The documentation for MQTT can be found [here](https://github.com/vives-project-xp/MusicLightTiles/wiki/Mqtt).  

### Server

#### How do I change the port of the backend?

Open the `compose.yaml` file and change the first number in the `ports` section of the backend service.  
An example for changing the port from `3000` to `3001`:  

```yaml
ports:
  - 3001:3000
```
