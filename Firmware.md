## Contents

1. [About](#about)
2. [Production](#production)
    1. [Prerequisites](#prerequisites)
    2. [Configuration](#configuration)
    3. [Deployment](#deployment)
    4. [F.A.Q.](#faq)
3. [Development](#development)

## About

The firmware is the software that runs on the ESP32 in the tile.
It is responsible for controlling the LEDs, playing sounds, detecting presence, etc.

## Production

### Prerequisites

The firmware is programmed using [PlatformIO](https://platformio.org/) in [Visual Studio Code](https://code.visualstudio.com/).
So if you want to build the firmware yourself, you need to install these tools first.
You can find instructions on how to do this by following the links above, starting with the installation of Visual Studio Code.

After you have installed the tools, you will need to clone this repository to your local machine.
You can do this by running the following command in your terminal:

```bash
git clone https://github.com/vives-project-xp/MusicLightTiles.git
```

Now we need to open the project in Visual Studio Code.
To do this, open Visual Studio Code and open the PlatformIO tab (the alien icon on the left).
In the PlatformIO tab, click the `Pick a folder` button under `Project Tasks`.
Now select the `Firmware` folder in the repository you just cloned.

You should now see the firmware files in the explorer on the left.
If you don't see the explorer, you can open it by clicking the `Explorer` button on the left.

You can now go to the next section to learn how to configure the firmware.

### Configuration

After you have opened the project in Visual Studio Code, you will need to configure the firmware.
To do this, copy the `src/secret-copy.h` file to `src/secret.h`.

In this new file, you will need to change the following values:

- `ssid`: The name of the WiFi network you want to connect to.
- `password`: The password of the WiFi network you want to connect to.

If you intend to use the MQTT mode, you will also need to change the following values:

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

### F.A.Q.

#### How can I add more sounds/songs?

To add more sounds/songs, you will need to add them to the `mp3` folder on the microSD card with a filename in the format `xxxx.mp3`, where `xxxx` is a number between 0000 and 9999 following the previous song's number.  
For example, if the last song is `0003.mp3`, the next song should be `0004.mp3`.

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

## Development

// TODO: Add development information