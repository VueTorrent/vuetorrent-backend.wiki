All endpoints are documented as sample HTTP requests in the [tests directory](https://github.com/VueTorrent/vuetorrent-backend/tree/main/tests).

> [!IMPORTANT]
> All endpoints, except the `/ping` route requires a valid SID token from qBittorrent.

## Healthcheck

A healthcheck route is available to test the app's status at any time.

`GET /ping` should return a 200 response with the content "pong" if the server is running.

## Configuration

Base route: `/config`

| Method | Path  | Description                                                |
|-|-|-|
| GET    | /     | Retrieve all key-value pairs from the configuration file   |
| GET    | /:key | Retrieve the value of a specific key                       |
| PUT    | /:key | Update or create key-value pairs in the configuration file |
| DELETE | /:key | Delete a pair in the configuration file                    |

For the PUT endpoint, the payload should be a JSON with a single `value` attribute.
See [tests files](https://github.com/VueTorrent/vuetorrent-backend/blob/main/tests/config.http) for sample requests.