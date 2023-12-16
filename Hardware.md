## Contents

1. [About](#about)
2. [Prerequisites](#prerequisites)
3. [Folder structure](#folder-structure)
4. [Versions](#versions)
    1. [V1.0](#v10)
        1. [Components](#components)
        2. [Electrical diagram](#electrical-diagram)
        3. [Needed tools](#needed-tools)
        4. [How to build](#how-to-build)
    2. [V1.5](#v15)
        1. [Changes](#changes)
        2. [Components](#components-1)
        3. [Electrical diagram](#electrical-diagram-1)
        4. [Needed tools](#needed-tools-1)
        5. [How to build](#how-to-build-1)
    3. [V2.0](#v20)
        1. [Changes](#changes-1)
        2. [Electrical diagram](#electrical-diagram-2)

## About

> [!IMPORTANT]
> This document is part of the developer documentation.

The hardware is the physical part of the MusicLightTiles project.
It houses the electronics and the LEDs that make the tiles work.

## Prerequisites

The 3d models are made with [Fusion 360](https://www.autodesk.com/products/fusion-360/overview), which is free for students and hobbyists.  
To edit the models you need to install Fusion 360 or another CAD program that can open `.f3d` and `.f3z` files.

The electrical diagrams are made in [Draw.io](https://app.diagrams.net/), which is a free online tool.

There are renders available in the `img` folder. These are made with [Blender](https://www.blender.org/), which is free and open source.
Information on how to install and use Blender can be found on their website and on YouTube.

## Folder structure

The hardware folder contains the following files and folders:

- `v1`: Contains the files for the first version of the hardware.
- `v1.5`: Contains the files for the first version of the hardware with some improvements.
- `v2`: Contains the files for the second version of the hardware.

Each version folder __can__ contain the following files and folders:

- `cura`: Contains cura project files for the 3d models.
- `Electrical diagram`: Contains the electrical diagram for the hardware.
- `stl`: Contains the stl files for the 3d models.
- `3d`: Contains the 3d models for the hardware.

If a file or folder is not present in a version folder, it means that it is not needed for that version.

## Versions

### V1.0

#### Components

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

This cost can be reduced by buying some parts in bulk.

#### Electrical diagram

[[https://github.com/vives-project-xp/MusicLightTiles/blob/develop/img/electrical_diagram_v1.png|alt=Electrical diagram]]

#### Needed tools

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

#### How to build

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

### V1.5

#### Changes

**Electrical diagram**
- Added 2 diodes and a pullup resistor to the data line of the ledstrip. (Because the signal had 3,3v high instead of 5v high, causing the ledstrip to not work properly.)
Note: This is not the proper way to convert 3,3v to 5v, but it works for now.

#### Components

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

#### Electrical diagram

[[https://github.com/vives-project-xp/MusicLightTiles/blob/develop/img/electrical_diagram_v1.5.png|alt=Electrical diagram]]

#### Needed tools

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

#### How to build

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

### V2.0

> [!IMPORTANT]
> V2.0 is still in development and has only been modeled at this point, so there is almost no documentation available yet.

#### Changes

**3d models**
- Remodeled the hole tile to be milled from wood instead of 3d printed.
- Changed the design of the base parts so they can be placed next to each other, and there wires can run underneath the tiles.

**Electrical diagram**
- Added a level shifter to the data line of the ledstrip. (This is the proper way to convert 3,3v to 5v.)

#### Electrical diagram

[[https://github.com/vives-project-xp/MusicLightTiles/blob/develop/img/electrical_diagram_v2.png|alt=Electrical diagram]]
