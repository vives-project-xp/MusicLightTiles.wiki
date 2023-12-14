## Contents

1. [About](#about)
2. [Production](#production)
    1. [Prerequisites](#prerequisites)
    2. [Configuration](#configuration)
    3. [Deployment](#deployment)
    4. [F.A.Q.](#faq)
3. [Development](#development)

## About

The server is the backend and frontend for the MusicLightTiles project.
It is responsible for serving the frontend, handling api requests, communicating with the tiles (using MQTT) and handling commands from [Project Master]().

## Production

### Prerequisites

The server is deployed using [Docker](https://www.docker.com/).  
To install Docker, you can follow the instructions on the [Docker website](https://docs.docker.com/get-docker/).  

After you have installed Docker, make sure you have cloned this repository to your local machine.  
You can do this by running the following command in your terminal:  

```bash
git clone https://github.com/vives-project-xp/MusicLightTiles.git
```

Then you will need to navigate to the `server` folder in the repository you just cloned.  
You can now go to the next section to learn how to configure the server.

### Configuration

After you have cloned the repository, you will need to configure the server.  
To do this, copy the `copy.env` file to `.env` and fill in the values as follows:

- `MQTT_SERVER`: The IP address or hostname of the MQTT server.
- `MQTT_PORT`: The port of the MQTT server.
- `MQTT_USER`: The username to use when connecting to the MQTT server. ()
- `MQTT_PASSWORD`: The password to use when connecting to the MQTT server.
- `MQTT_ROOT_TOPIC`: The root topic the tiles use when publishing and subscribing to MQTT topics.

If you filled in all the values, you can go to the next section to learn how to deploy the server.

### Deployment

> [!NOTE]
> Make sure you are in the `server` folder in the repository you cloned before continuing.  

If you have installed Docker and configured the server, you can now deploy the server.  
To do this, run the following command in your terminal:  

```bash
docker compose up
```

If everything went well, you should now see the server running in the terminal.  
You should now be able to access the frontend by going to [http://localhost:8080](http://localhost:8080).

### F.A.Q.

#### How do I change the port of the frontend or backend?

Open the `compose.yaml` file and change the first number in the `ports` section of the service you want to change.  
Example for changing the port of the frontend from `8080` to `8081`:

```yaml
ports:
  - 8081:80
```

#### How can I use the backend api?

The backend has a WebSocket api that can be used to communicate with the tiles.
It is available at `ws://localhost:3000`.

You can find the documentation for the api [here](https://github.com/vives-project-xp/MusicLightTiles/wiki/Api).

## Development

// TODO: Add development information