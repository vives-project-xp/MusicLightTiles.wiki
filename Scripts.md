## Contents

1. [About](#about)
2. [Emulator](#emulator)
    1. [Prerequisites](#prerequisites)
    2. [How to use](#how-to-use)
    3. [How it works](#how-it-works)
3. [Tester](#tester)
    1. [Prerequisites](#prerequisites-1)
    2. [How to use](#how-to-use-1)
    3. [How it works](#how-it-works-1)

## About

> [!IMPORTANT]
> This document is part of the developer documentation.

The scripts are used to emulate and test the tiles.
These scripts can be used to help during development or to test a tile once it is built.

## Prerequisites

All the scripts are written in [Python](https://www.python.org/).
It is recommended to use [Visual Studio Code](https://code.visualstudio.com/) as your IDE.
Instructions on how to install these tools can be found in the links above, starting with Python.

After installing Python, you will also need to install the required libraries.
This can be done by installing the libraries in the `requirements.txt` file (each script has its own `requirements.txt` file).
To do this, run `pip install -r requirements.txt` in the folder of the script you want to run.

## Scripts

There are currently 2 scripts available:

- [Emulator](#emulator)
- [Tester](#tester)

### Emulator

The emulator script is used to emulate the tiles (in mqtt mode).
It will create a virtual tile that can be controlled using mqtt.
This script can be used to test the server without having to use a physical tile, it also provides a way to test the server with a lot of tiles at the same time (to test the performance of the server).

#### Configuration

Before you can use the emulator, you will need to configure it.
To do this, copy the `copy.env` file and rename it to `.env`.
Then open the `.env` file and change the values to match your setup.

Here is an overview of the values you should change:

- `MQTT_HOST` - The hostname or ip address of the mqtt broker.
- `MQTT_PORT` - The port of the mqtt broker.
- `MQTT_USERNAME` - The username to use when connecting to the mqtt broker.
- `MQTT_PASSWORD` - The password to use when connecting to the mqtt broker.
- `ROOT_TOPIC` - The root topic to use when connecting to the mqtt broker.
- `RANDOM_PRESENCE` - Whether or not to use random presence values. This should be `True` or `False`.

#### How to use

To use the emulator, run `python main.py` in the `scripts/emulator` folder.
This will start the emulator and ask you how many tiles you want to emulate.
After entering the amount of tiles, the emulator will start and you can control the tiles using mqtt.
When you want to stop the emulator, press `Enter` in the terminal and wait for the emulator to stop, this can take a few seconds.

#### How it works

The emulator works by creating a virtual tile for each tile you want to emulate.
Each virtual tile runs in its own process, this allows each tile to run at the same time and with its own data.
Each tile functions the same as a physical tile, it has its own mqtt client to process the mqtt messages.
If you look at the code, you will see that the emulator is basically a copy of the tile code, but with some changes to make it work as an emulator and because it is written in Python instead of C++.

### Tester

The tester script is used to test a tile (in mqtt mode).
It tests if the tile is sending the correct data to the mqtt broker and if the received data is correctlty processed (leds light up correctly, audio is played, ...).

#### Configuration

Before you can use the tester, you will need to configure it.
To do this, copy the `copy.env` file and rename it to `.env`.
Then open the `.env` file and change the values to match your setup.

Here is an overview of the values you should change:

- `MQTT_HOST` - The hostname or ip address of the mqtt broker.
- `MQTT_PORT` - The port of the mqtt broker.
- `MQTT_USERNAME` - The username to use when connecting to the mqtt broker.
- `MQTT_PASSWORD` - The password to use when connecting to the mqtt broker.
- `MQTT_BASE_TOPIC` - The base topic to use when connecting to the mqtt broker, should be the same as the one you used when configuring the tile.

#### How to use

To use the tester, run `python main.py` in the `scripts/tester` folder.
This will start the tester and ask you what tile you want to test.

#### How it works

The tester works by subscribing to the `self` topic of all the tiles.
It then gives you a list of all the tiles and asks you which one you want to test.
After selecting a tile, it will send a test command to the tile and wait for the tile to respond.
When the tile responds, it will check if the response is correct and ask you if you see any hardware changes.
When all the tests are done, it will show you the results of each test and a total score.
After this, it will ask you if you want to test another tile, if you do, it will start over, if you don't, it will stop.