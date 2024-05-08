# Quickstart

To start using the backend, you can look at the provided [docker-compose.yml file](https://github.com/VueTorrent/vuetorrent-backend/blob/main/docker-compose.yml) and merge it into your existing qBittorrent docker configuration.

Once it's done, head to your VueTorrent's settings page and fill in the address where the backend is accessible.

## Docker

This repository provides a Docker image to use it directly.

### Using Github Container Registry

Pull the image from the [GitHub Container Registry](https://github.com/VueTorrent/vuetorrent-backend/pkgs/container/vuetorrent-backend):

```bash
docker pull ghcr.io/vuetorrent/vuetorrent-backend
docker run -e "QBIT_BASE=http://host.docker.internal:8080" --network=host -p "3000:3000" -v "./data:/app/data" ghcr.io/vuetorrent/vuetorrent-backend
```

Or from the included [`docker-compose.yml` file](https://github.com/VueTorrent/vuetorrent-backend/blob/main/docker-compose.yml):

```bash
docker compose pull
docker compose up -d
```

Note: To target a specific version of the image, you must edit the `docker-compose.yml` file and change the image tag.
See [this doc](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#pull-by-digest) for more information.

### From source

You'll have to toggle the comment of build and image attribute in `docker-compose.yml` to use the local image.

```yml
### Before:
#build: .
image: ghcr.io/vuetorrent/vuetorrent-backend:latest

### After:
build: .
#image: ghcr.io/vuetorrent/vuetorrent-backend:latest
```

```bash
docker compose build
docker compose up -d
```

## From source

```bash
# Clone the repository
git clone git@github.com:VueTorrent/vuetorrent-backend.git

# Navigate to the project directory
cd vuetorrent-backend

# Install dependencies
npm install

# Start the server
npm start
```

This will start the Node.js server on port 3000 by default.

## Examples

Given the following configuration:
- Provided `docker-compose.yml` file
- Container running on a server with IP `192.168.1.99` and port 8081

You will need to
- Add this address in VueTorrent: `http://192.168.1.99:8081/`
- Ping check is accessible at: `http://192.168.1.99:8081/ping`

## Healthcheck

To test whether the backend is accessible, you can go to the `/ping` page of the backend. It should respond with a `pong` text.

## Troubleshooting

If the ping doesn't respond correctly, Make sure that:

- The container / app is running.
- For a docker container, port 3000 has been forwarded to your host machine (you must change the left side of the port mapping).

If the ping respond correctly BUT the backend doesn't work, make sure that the `QBIT_BASE` environment variable is correct. It should point to the qBittorrent URL accessible from the container.
- If on the same docker network, you can use the service name.
- If on a different docker network, you can use the `host.docker.internal` to refer to the host machine.
- If on a different machine, simply put the qBittorrent URL you're using to access the WebUI.

## Caveats

Due to qBittorrent's SID cookie security policy, the backend can't be used on different hostnames, see [#13](https://github.com/VueTorrent/vuetorrent-backend/issues/13).

Which means that the only way to have the backend to work is by using different explicit ports or subroutes on the same host. **Reverse proxy aren't compatible.**

All these setups should work:

| qBittorrent URL                | Backend URL                       |
|--------------------------------|-----------------------------------|
| http://<area>192.168.1.1:8080        | http://<area>192.168.1.1:8081           |
| http://<area>server.example.com:8080 | http://<area>server.example.com:8081    |
| http://<area>server.example.com/qbit | http://<area>server.example.com/backend |

Where this won't:

| qBittorrent URL                      | Backend URL                             |
|--------------------------------------|-----------------------------------------|
| http://<area>qbit.example.com        | http://<area>backend.example.com        |

> [!WARNING]
> You can disable authentication check to fix this by specifying the `DISABLE_AUTH=true` environment variable.
> 
> Please note that this **should not** be enabled on insecure environments as it may allow access from unknown devices.
