## Automatic updates

vuetorrent-backend manages its own copy of VueTorrent, allowing it to auto-update without interactions and interuptions. `node-scheduler` is running update check periodically.

This option is disabled by default.

Delay between checks can be configured using the `UPDATE_VT_CRON` environment variable.
See more about the expected format [in their docs](https://www.npmjs.com/package/node-schedule#cron-style-scheduling).

## Configuration store

TOO

## Healthcheck

TODO