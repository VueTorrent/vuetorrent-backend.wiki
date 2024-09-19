## 2.0 Upgrade

2.0 version introduced a BIG rework to allow for better security regarding users using the backend with a reverse proxy, see [#13](https://github.com/VueTorrent/vuetorrent-backend/issues/13).

To mitigate this issue, vuetorrent-backend now acts as an intermediary between qBittorrent and your browser. This change isn't effortless and thus needs small adjustments from 1.0 architecture.

### Simple example

#### Before

Let's assume 2 containers:
- The first one for **qBittorrent** which has a VueTorrent mount.
- The second one for **vuetorrent-backend** which only stores data.

```yml
services:
  qbit:
    container_name: qbit
    image: linuxserver/qbittorrent:latest
    restart: unless-stopped
    volumes:
      - "./docker/config:/config"
      - "./docker/downloads:/downloads"
      - "./vuetorrent:/vuetorrent"
    ports:
      - "8080:8080"
    environment:
      - WEBUI_PORT=8080

  vt-backend:
    image: ghcr.io/vuetorrent/vuetorrent-backend:latest
    container_name: vuetorrent-backend
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - QBIT_BASE=http://qbit:8080
    volumes:
      - "./docker/vuetorrent-backend:/app/data"
```

#### After

The new architecture forces us to handle all requests inside the backend. To fix this issue and to provide auto-update feature inside the backend,the volume mount isn't needed anymore, as the backend manages its own installation inside the container.

Some more environment variables has also been added.

```yml
services:
  qbit:
    container_name: qbit
    image: linuxserver/qbittorrent:latest
    restart: unless-stopped
    volumes:
      - "./docker/config:/config"
      - "./docker/downloads:/downloads"
      # - "./vuetorrent:/vuetorrent"    # This mount can be removed safely
    # qBittorrent don't need to be accessed from the outside anymore
    # ports:
    #   - "8080:8080"
    environment:
      - WEBUI_PORT=8080

  vt-backend:
    image: ghcr.io/vuetorrent/vuetorrent-backend:latest
    container_name: vuetorrent-backend
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      # This controls the location of VueTorrent's synced configuration
      # MUST match the 1st volume mount (only the right part)
      - CONFIG_PATH=/config
      - QBIT_BASE=http://qbit:8080
      # This controls the location of the vuetorrent installation
      # which will be managed by the backend
      # MUST match the 2nd volume mount (only the right part)
      - VUETORRENT_PATH=/vuetorrent
    volumes:
      # This volume mount has changed from /app/data to ${CONFIG_PATH}
      - "./docker/vuetorrent-backend:/config"
      - "./vuetorrent:/vuetorrent"
```

> [!TIP]
> 
> When using a reverse proxy, it may be wise to change your host rules according to this rework.
> 
> The qBittorrent rule can be moved to the backend if using the container name in the QBIT_BASE env. This change should be transparent as all api requests are forwarded to qBittorrent.