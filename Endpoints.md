# Endpoints

## Configuration

Base route: `/config`

| Method | Path  | Description                                                |
|-|-|-|
| GET    | /     | Retrieve all key-value pairs from the configuration file   |
| GET    | /:key | Retrieve the value of a specific key                       |
| PUT    | /:key | Update or create key-value pairs in the configuration file |
| DELETE | /:key | Delete a pair in the configuration file                    |
