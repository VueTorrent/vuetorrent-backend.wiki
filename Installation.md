To start using the backend, you can look at the provided [docker-compose.yml file](https://github.com/VueTorrent/vuetorrent-backend/blob/main/docker-compose.yml) and merge it into your existing qBittorrent docker configuration.

Once it's done, head to your VueTorrent's settings page and fill in the address where the backend is accessible.

## Examples

Given the following configuration:
- Provided `docker-compose.yml` file
- Container running on a remote server with SSL/TLS
- Bound the IP address of the running backend to `vt-backend.example.com`

You will need to
- Add this address in VueTorrent: `https://vt-backend.example.com/`
- Ping check is accessible at: `https://vt-backend.example.com/ping`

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
