## Contents

1. [About](#about)
2. [Backend](#backend)
    1. [Prerequisites](#prerequisites)
    2. [Libraries](#libraries)
    3. [Files](#files)
    4. [How the Backend Works](#how-the-backend-works)
        1. [MQTT Client](#mqtt-client)
        2. [Websocket Server](#websocket-server)
3. [Frontend](#frontend)
    1. [Prerequisites](#prerequisites-1)
4. [How to deploy the server](#how-to-deploy-the-server)

## About

> [!IMPORTANT]
> This document is part of the developer documentation.  

> [!IMPORTANT]
> The frontend is not finished yet, but this document will still mention it, since it will be part of the server once it is finished.  

The server is the backend and frontend of the project.  
It is responsible for handling api requests, communicating with the tiles (using MQTT), handling commands from [Project Master](https://github.com/vives-project-xp/ProjectMaster) and handling commands from the frontend (not finished yet).  

## Backend

The backend is responsible for handling api requests, communicating with the tiles (using MQTT) and handling commands from [Project Master](https://github.com/vives-project-xp/ProjectMaster).  
Because the backend controls the tiles, it is also called the control part of the server.  

### Prerequisites

The server is written in [Python](https://www.python.org/).  
It is recommended to use [Visual Studio Code](https://code.visualstudio.com/) as your IDE.  
Instructions on how to install these tools can be found in the links above, starting with Python.  

To deploy the server, you will need to install [Docker](https://www.docker.com/).  
Instructions on how to install Docker can be found [here](https://docs.docker.com/get-docker/).  

Because the frontend is not finished yet, we will be using [Postman](https://www.postman.com/) to test the backend.  
Instructions on how to install Postman can be found [here](https://www.postman.com/downloads/).  

### Libraries

> [!NOTE]
> There is no need to install these libraries manually, They can be installed automatically using the `requirements.txt` file.  
> To do this, run `pip install -r requirements.txt` in the `server/control` folder.  

The server uses the following libraries:

- [paho-mqtt](https://pypi.org/project/paho-mqtt/) - MQTT client library
- [websockets](https://pypi.org/project/websockets/) - Websocket server library

### Files

The files for the backend can be found in the `server/control` folder.  
Here is an overview of the files and their purpose:

- `Dockerfile` - Dockerfile for the server used to deploy it.
- `requirements.txt` - List of required libraries for the backend.
- `main.py` - Main file for the backend.
- `pixel.py` - Pixel data class, used to represent a pixel or LED on a tile.
- `tile.py` - Tile class, used to represent a tile.

### How the Backend Works

The backend contains 2 parts, the MQTT client and the websocket server.  
These parts are both started in the `main.py` file and run asynchronously (next to each other).  
First, the MQTT client is started and connected to the MQTT broker.  
Then, the websocket server is started and listens for incoming connections.  
Each of these parts is explained in more detail below.  

#### MQTT Client

The MQTT client is responsible for communicating with the tiles and handling commands from [Project Master](https://github.com/vives-project-xp/ProjectMaster).  
It does this by subscribing to the `self` topic of all the tiles and checking for incoming messages.   
When a message is received, it looks if its a command from a tile it knows about.  
If it doesn't know the tile, it will add it to the list of tiles, get its current state (by sending mqtt command) and process the message further.  
If it does know the tile, it will process the message further.  
The message is processed by checking who it came from the tile or [Project Master](https://github.com/vives-project-xp/ProjectMaster) and what the command is.  
After this, the message is processed further depending on the command, current state and who it came from.

The MQTT client also sends commands to the tiles.  
This is done when the websocket server or [Project Master](https://github.com/vives-project-xp/ProjectMaster) asks it or if a new tile is added.  

Following are a few flowcharts of how the MQTT client works:

> [!NOTE]
> These flowcharts aer made to make you understand the flow of the MQTT client.  
> Some things are simplified or left out for clarity.  

##### MQTT Client - Start

```mermaid
flowchart TD
    A[configure client] -->B
    B[connect to broker] -->C
    C[start client loop] -->D
    D[set mqtt started event] -->E
    E[keep client alive forever]
```

##### MQTT Client - On Message Received

```mermaid
flowchart TD
    A(on message) -->B
    B[get tilename from topic] -->C
    C{does tile exist} -->|yes|D
    C -->|no|H
    D{comes from project master} -->|no|E
    D -->|yes|L
    E{comes from tile} -->|yes|F
    F[tile.update_state] --> G
    G[send new state to all subscribed ws cients]
    H[add tile to tile list] -->I
    I[subscribe to necessary topics] -->J
    J[get current tile state] -->K
    K[send new tilename to all subscribed ws cleints] -->D
    L[process_pm_command]
```

#### Websocket Server

The websocket server is responsible for handling commands from the frontend or any other client that connects to it.  
It does this by listening for incoming connections and checking for incoming messages.  
When a new connection is made, it will add it to the list of connections and send a welcome message.  
When a message is received, it will process it further depending on the command and who it came from.  
More information about the different messages and payloads can be found in the [API](https://github.com/vives-project-xp/MusicLightTiles/wiki/API) documentation.  

Following is a flowchart of how the websocket server works:

> [!NOTE]
> This flowchart is made to make you understand the flow of the websocket server.  
> Some things are simplified or left out for clarity.

##### Websocket Server - Start

```mermaid
flowchart TD
    A[serve websocket] -->B
    B[add handler for websocket events] -->C
    C[keep server alive forever]
```

##### Websocket Server - On event

```mermaid
flowchart TD
    A(on websocket event) -->B
    B{connection ended} -->|no|C
    B -->|yes|F
    C{new connection} -->|no|D
    C -->|yes|G
    D[convert message to json] -->E
    E[process message]
    F[remove all subscribtions]
    G[send welcome message]
```

## Frontend

> [!IMPORTANT]
> As mentioned above, the frontend is not finished yet.  
> Following is the documentation for the frontend as it is now.  

The frontend is an application that allows the user to control the tiles via the server.   
Because of this, the user can control multiple tiles at once without having to enter any commands.  
It is made to be web first, but it can also be used as an android or desktop application.  

### Prerequisites

The frontend is made with [Flutter](https://flutter.dev/).  
More information about how to install Flutter can be found [here](https://flutter.dev/docs/get-started/install).  

> [!NOTE]
> This is all the frontend documentation for now.

## How to deploy the server

To deploy the server, you will need to install [Docker](https://www.docker.com/).  
This is explained in the [Prerequisites](#prerequisites) section.  

Once you have Docker installed, you can deploy the server by running the following command in the `server` folder:

```bash
docker-compose up
```

This will build the backend and frontend images and start the containers.  
You should now be able to access the frontend by going to [http://localhost:8080](http://localhost:8080) and the backend api by going to [http://localhost:3000](http://localhost:3000).  
If you are not working on the machine that is running the server, you will need to replace `localhost` with the IP address or hostname of the machine.  
