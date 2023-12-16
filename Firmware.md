## Contents

1. [About](#about)
2. [Prerequisites](#prerequisites)
3. [Libraries](#libraries)
4. [Files](#files)
5. [How the firmware works](#how-the-firmware-works)
   1. [Firmware structure](#firmware-structure)
   2. [Function overview](#function-overview)
   3. [Program flow](#program-flow)
      1. [Demo mode](#demo-mode)
         1. [Demo mode flowchart](#demo-mode-flowchart)
         2. [demo_setup() flowchart](#demo_setup-flowchart)
         3. [demo_loop() flowchart](#demo_loop-flowchart)
      2. [MQTT mode](#mqtt-mode)
         1. [MQTT mode flowchart](#mqtt-mode-flowchart)
         2. [mqtt_setup() flowchart](#mqtt_setup-flowchart)
         3. [mqtt_loop() flowchart](#mqtt_loop-flowchart)
6. [How to build and upload the firmware](#how-to-build-and-upload-the-firmware)

## About

> [!IMPORTANT]
> This document is part of the developer documentation.

The firmware is the software that runs on the ESP32 microcontroller in the tile.
It is responsible for controlling the LEDs, playing sounds, detecting presence, etc.

If you have any questions please look at the [FAQ](https://github.com/vives-project-xp/MusicLightTiles/wiki/Build-Guide#faq) in the Build Guide or ask it in the [Discussions](https://github.com/vives-project-xp/MusicLightTiles/discussions) tab on GitHub.

## Prerequisites

The firmware is written in C++ and uses the arduino framework.  
It is programmed using [PlatformIO](https://platformio.org/) in the [Visual Studio Code](https://code.visualstudio.com/) IDE.  
Instructions on how to install these tools can be found in the links above, starting with Visual Studio Code.  

## Libraries

> [!NOTE]
> When first opening the project in Visual Studio Code, You can get errors about missing libraries.  
> This can be fixed by building the project once, which will download needed libraries.  

The firmware uses the following libraries:

- [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel?utm_source=platformio&utm_medium=piohome) for controlling the LEDs
- [ArduinoJson](https://github.com/bblanchon/ArduinoJson?utm_source=platformio&utm_medium=piohome) for parsing JSON
- [DFRobotDFPlayerMini](https://github.com/DFRobot/DFRobotDFPlayerMini?utm_source=platformio&utm_medium=piohome) for controlling the music player
- [PubSubClient](https://github.com/knolleary/pubsubclient?utm_source=platformio&utm_medium=piohome) for MQTT communication

## Files

The firmware consists of the following files:

- `src/main.cpp` is the main file that runs the firmware, it contains the `setup()` and `loop()` functions you might know from Arduino.
- `src/secrer-copy.h` is a copy of `src/secret.h` that contains the WiFi credentials and MQTT server address. If you add anything to `src/secret.h`, make sure to copy it to `src/secret-copy.h` as well.
- `platformio.ini` is the configuration file for PlatformIO. It contains the board configuration, library dependencies, etc. It also contains the baud rate for serial communication, which is set to 115200 by default.

These are the files that you will be working with most of the time, and the only ones you should need to change.

## How the firmware works

The firmware contains quite a lot of code, so We won't go into detail about how every single line works.
Instead, We will give a brief overview of how the firmware works, and how the different parts interact with each other.

### Firmware structure

The firmware is structured in a way that hopefully makes it easy to understand and extend.
It consists of the following parts:

1. `Includes` - This is where all the nessesary libraries are imported.
2. `Constants, variables and objects` - This is where all the constants, variables and objects are declared for use in the rest of the code. If you don't know the default value of a variable, it is probably declared here.
3. `Function Prototypes` - This is where all the functions are declared. This is nessesary because some functions call each other, and if they are not declared before they are used, the compiler will throw an error.
4. `Functions` - This is where all the functions are defined. This is where the actual code is written.

### Function overview

The firmware has a lot of functions, starting with the `setup()` and `loop()` functions that are called by the Arduino framework.

- `setup()` - This function is called once when the microcontroller starts up. It is used to initialize the microcontroller and set up the different components.
- `loop()` - This function is called repeatedly after `setup()` has finished. It is used to run the main code of the firmware.

We also have other functions that are called by the `setup()` and `loop()` functions.

- `demo_setup()` - This function is called by `setup()` and is used to set up the demo mode. It is only called if the demo mode is enabled.
- `demo_loop()` - This function is called by `loop()` and is used to run the demo mode. It is only called if the demo mode is enabled.
- `mqtt_setup()` - This function is called by `setup()` and is used to set up the MQTT mode. It is only called if the MQTT mode is enabled.
- `mqtt_loop()` - This function is called by `loop()` and is used to run the MQTT mode. It is only called if the MQTT mode is enabled.

Then we have functions that are called by the demo and MQTT modes.

- `callback()` - This function is called by the MQTT library when a message is received. It is used to parse the message and set the state of the tile accordingly.
- `connectToWifi()` - This function is used to connect to the WiFi network. It is called by `mqtt_setup()` and `mqtt_loop()` (if the wifi is not connected).
- `disconnectFromWifi()` - This function is used to disconnect from the WiFi network. It is called by `mqtt_loop()` (to gracefully disconnect before attempting to reconnect or a reboot).
- `connectToMqtt()` - This function is used to connect to the MQTT server and do the initial publishes and subscribes. It is called by `mqtt_setup()` and `mqtt_loop()` (if the MQTT server is not connected).
- `disconnectFromMqtt()` - This function is used to disconnect from the MQTT server and publish an offline message. It is called by `mqtt_loop()` (to gracefully disconnect before attempting to reconnect or a reboot).
- `updateSystem()` - This is a boolean function that is used to update the system state, if anything has changed. It is called by `mqtt_loop()` and returns `true` if the system state has changed and `false` if it hasn't.
- `updateUptime()` - This is a boolean function that is used to update the uptime, if the interval has passed. It is called by `updateSystem()` and returns `true` if the uptime has changed and `false` if it hasn't.
- `getSystemState()` - This is a string function that returns a JSON string containing the system state. It is called in the `mqtt_loop()` function when `updateSystem()` returns `true`.
- `updateAudio()` - This is a boolean function that is used to update the audio state, if anything has changed. It is called by `mqtt_loop()` and `demo_loop()` and returns `true` if the audio state has changed and `false` if it hasn't.
- `audioPlayerStateChanged()` - This is a boolean function that checks if the audio player state has changed. It is called by `mqtt_loop()` and returns `true` if the audio player state has changed and `false` if it hasn't.
- `getAudioState()` - This is a string function that returns a JSON string containing the audio state. It is called in the `mqtt_loop()` function when `updateAudio()` or `audioPlayerStateChanged()` returns `true`.
- `updateLights()` - This is a boolean function that is used to update the lights state, if anything has changed. It is called by `mqtt_loop()` and `demo_loop()` and returns `true` if the lights state has changed and `false` if it hasn't.
- `getLightsState()` - This is a string function that returns a JSON string containing the lights state. It is called in the `mqtt_loop()` function when `updateLights()` returns `true`.
- `updatePresence()` - This is a boolean function that is used to check if the presence state has changed. It is called by `mqtt_loop()` and `demo_loop()` and returns `true` if the presence state has changed and `false` if it hasn't.
- `getPresenceState()` - This is a string function that returns a JSON string containing the presence state. It is called in the `mqtt_loop()` function when `updatePresence()` returns `true`.

### Program flow

The program has two main modes: Demo mode and MQTT mode.
The tile behaves differently depending on which mode is enabled, so let's take a look at how they work.

#### Demo mode

Just like any other Arduino program, the firmware starts by calling the `setup()` function.  
This function is used to initialize the microcontroller and set up the different components.  
It sets up everything that isn't specific to the demo or MQTT mode, such as the serial monitor, the audio player and the lights.  
After that, it calls the `demo_setup()` function, which sets up everything that is specific to the demo mode.  

After the `setup()` function has finished, the microcontroller starts calling the `loop()` function repeatedly.  
This function is used to run the main code of the firmware.  
Because the demo mode is enabled, it calls the `demo_loop()` function, which runs the demo mode.  

The `demo_loop()` function starts by checking if the presence state has changed.  
If it has, it checks if the detects presence or not.  
If presence is detected, it plays a sound and turns the lights to green.  
If presence is not detected, it stops playing the sound and turns the lights to red.  

This is then repeated until the microcontroller is rebooted or the mode is changed (which also requires a reboot).

Following flowcharts show the flow of the demo mode.

> [!NOTE]
> These flowcharts are made to make you understand the flow of the demo mode.
> Some things are simplified or left out for clarity.

##### Demo mode flowchart

```mermaid
flowchart TD
    A[setup] --> B
    B[demo_setup] --> C
    C[loop] --> D
    D[demo_loop] --> |Repeat Forever|C
    D --> |Reboot|A
```

##### demo_setup() flowchart

```mermaid
flowchart TD
    S(demo_setup) -->A
    A[sound = 'Mario Jump'] -->B
    B[volume = 30] -->C
    C[audio_loop = true] -->D
    D[brightness = 150]
```

##### demo_loop() flowchart

```mermaid
flowchart TD
    S(demo_loop) -->A
    A{updatePresence} --> |Yes|B
    B{presence} --> |No|C
    B--> |Yes|G
    C[fill pixels with red] -->D
    D[audio_mode = 4] --> E
    E[updateLights] -->F
    F[updateAudio]
    G[fill pixels with green] -->H
    H[audio_mode = 1] -->E
```

#### MQTT mode

Just like the demo mode above, the firmware starts by calling the `setup()` function.  
This function is used to initialize the microcontroller and set up the different components.  
It sets up everything that isn't specific to the demo or MQTT mode, such as the serial monitor, the audio player and the lights.  
After that, it calls the `mqtt_setup()` function, which sets up everything that is specific to the MQTT mode.  
This includes connecting to the WiFi network and the MQTT broker, and publishing and subscribing to the correct topics.  

After the `setup()` function has finished, the microcontroller starts calling the `loop()` function repeatedly.  
This function is used to run the main code of the firmware.  
Because the MQTT mode is enabled, it calls the `mqtt_loop()` function, which runs the MQTT mode.  

The `mqtt_loop()` function starts by checking if it is still connected to the WiFi network and the MQTT broker.  
Then it calls the `client.loop()` function, which keeps the MQTT connection alive and checks for incoming messages.  
If a message is received, it calls the `callback()` function, which parses the message and sets the state of the tile accordingly.  

Now that the state of the tile has been updated, we check if a reboot is required, and if it is, we reboot the microcontroller.  
If a reboot is not required, we check all the different states to see if they have changed, and if they have, we publish the new states to the MQTT broker.  
This includes the system state, the audio state, the lights state and the presence state.  
Each of these states has their own topic, which is used to publish the state to the MQTT broker. More information about this can be found in the [MQTT documentation](https://github.com/vives-project-xp/MusicLightTiles/wiki/MQTT).  
When all the states have been checked for changes, the loop starts over again.

This is repeated until the microcontroller is rebooted or the mode is changed (which also requires a reboot).

Following flowcharts show the flow of the MQTT mode.

> [!NOTE]
> These flowcharts are made to make you understand the flow of the MQTT mode.
> Some things are simplified or left out for clarity.

##### MQTT mode flowchart

```mermaid
flowchart TD
    A[setup] --> B
    B[mqtt_setup] --> C
    C[loop] --> D
    D[mqtt_loop] --> |Repeat Forever|C
    D --> |Reboot|A
```

##### mqtt_setup() flowchart

```mermaid
flowchart TD
    S(mqtt_setup) -->A
    A[device_name = mac address] -->B
    B[wifi hostname = device_name] -->C
    C[connectToWifi] -->D
    D[configure mqtt] -->E
    E[connectToMqtt]
```

##### mqtt_loop() flowchart

```mermaid
flowchart TD
    Z(mqtt_loop) -->A
    A{wifi connected} -->|Yes|B
    A-->|No|J
    B{mqtt connected} -->|Yes|C
    B-->|No|L
    C{client.loop} -->|no callback|D
    C -->|callback|N
    D{reboot} -->|No|E
    D -->|Yes|O
    E{updateSystem} -->|No|F
    E --> |Yes|P
    F{updateAudio or audioPlayerStateChanged} -->|No|G
    F -->|Yes|Q
    G{updateLights} -->|No|H
    G -->|Yes|S
    H{updatePresence}
    H -->|Yes|T
    J[disconnectFromWifi] -->K
    K[connectToWifi] -->B
    L[disconnectFromMqtt] -->M
    M[connectToMqtt] -->C
    N[callback] -->D
    O(ESP reboot)
    P[publish system state] -->F
    Q[publish audio state] -->G
    S[publish lights state] -->H
    T[publish presence state]
```

## How to build and upload the firmware

To build the firmware, open the `firmware` folder in Visual Studio Code and click on the PlatformIO icon in the sidebar.  
You should then see a list of tasks, including `Build`, `Upload` and even `Monitor` (which opens a serial monitor, so you don't have to use PuTTY).  

Make sure that you connect the ESP32 microcontroller to your computer using a USB cable before uploading the firmware, otherwise it won't work.  
