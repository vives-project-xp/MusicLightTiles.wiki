## Contents

1. [About](#about)
2. [Hardware](#hardware)
    TODO: ADD HARDWARE SECTION
3. [Firmware](#firmware)
    1. [Prerequisites](#prerequisites)
    2. [Configuration](#configuration)
    3. [Deployment](#deployment)
4. [Server](#server)
    1. [Prerequisites](#prerequisites-1)
    2. [Configuration](#configuration-1)
    3. [Deployment](#deployment-1)
5. [F.A.Q.](#faq)
    1. [Hardware](#hardware-1)
    2. [Firmware](#firmware-1)
    3. [Server](#server-1)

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
It houses the electronics and the LEDs that make the tiles work.

TODO: ADD HARDWARE SECTION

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

If you intend to use the [MQTT](TODO: ADD LINK TO README SECTION) mode, you will also need to change the following values:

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
> If you want to use the tiles in DEMO mode, you can skip this section.  
> More info about the different modes can be found [here](TODO: ADD LINK TO README SECTION).  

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

## F.A.Q.

This section contains frequently asked questions about the project.
If you have a question that is not answered here, you can ask it in the [Discussions](https://github.com/vives-project-xp/MusicLightTiles/discussions) section of the repository.

### Hardware

TODO: ADD HARDWARE F.A.Q.

### Firmware

#### How can I add more sounds/songs?

To add more sounds/songs, you will need to add them to the `mp3` folder on the microSD card with a filename in the format `xxxx.mp3`, where `xxxx` is a number between 0000 and 9999 following the previous song's number.  
For example, if the last song is `0003.mp3`, the next song should be `0004.mp3`.  
Make sure you do this one by one in order, as the mp3-player will look at the order in which the files where added to the microSD card.  
If you want to insert a song between two existing songs, you will need to rename all the songs after the new song, and add them back again in the correct order.  

Then, you will need to add the name of the song to the end of the `songs` array in the `src/main.cpp` file (if you add multiple songs, make sure to add them in the same order as the filenames).  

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
