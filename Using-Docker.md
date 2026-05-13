### How to set up Docker

## Quick run

```
docker run -d --name zap2xml \
  -v /path/to/output:/xmltv \
  -e OUTPUT_FILE=/xmltv/xmltv.xml \
  ghcr.io/jesmannstl/zap2xml:latest
```

## Docker Compose (Recommended)

```
services:
  zap2xml:
    container_name: zap2xml
    image: ghcr.io/jesmannstl/zap2xml:latest
    environment:
      OUTPUT_FILE: /xmltv/xmltv.xml
    volumes:
      - ./xmltv:/xmltv
    restart: unless-stopped
```
**Note**: This is a Node.js application, not PHP. Do not use `php zap2xml.php` commands with this container.

### Environment variables

| Variable          | Description                                                                                                     | Default                          |
| ----------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| `LINEUP_ID`       | Lineup ID; Read more in the [Wiki](https://github.com/jef/zap2xml/wiki/Retrieving-Lineup-ID)                    | `USA-lineupId-DEFAULT` (Attenna) |
| `TIMESPAN`        | Timespan in hours (up to 360 = 15 days, default: 72)                                                             | 72                               |
| `PREF`            | User Preferences, comma separated list. `m` for showing music, `p` for showing pay-per-view, `h` for showing HD | (empty)                          |
| `COUNTRY`         | Country code (default: `USA`)                                                                                   | USA                              |
| `POSTAL_CODE`     | Postal code of where shows are available. Only required for Over the Air as long as COUNTRY and LINEUP_ID valid | -                                |
| `USER_AGENT`      | Custom user agent string for HTTP requests.                                                                     | Uses random if not specified     |
| `TZ`              | Timezone                                                                                                        | System default                   |
| `SLEEP_TIME`      | Sleep time before next run in seconds (default: 21600, Only used with Docker.)                                  | 21600                            |
| `OUTPUT_FILE`     | Output file name (default: xmltv.xml)                                                                           | xmltv.xml                        |
| `APPEND_ASTERISK` | Set `TRUE` to add * to Programs that are New or Live                                                            | FALSE                            |
| `MEDIA_PORTAL`    | Set `TRUE` to list `<episode-num system="xmltv_ns">` tag before others to display                               |                                  | 

