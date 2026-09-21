### Command Line Arguments


| Argument           | Description                                                                                                     | Default                          |
| -----------------  | --------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| `--lineupId`       | Lineup ID; Read more in the [Wiki](https://github.com/JCBird1012/zap2xml/wiki/Finding-a-Lineup-ID)                    | `USA-lineupId-DEFAULT` (Attenna) |
| `--timespan`       | Timespan in hours (up to 360 = 15 days, default: 72)                                                            | 72                               |
| `--pref`           | User Preferences, comma separated list. `m` for showing music, `p` for showing pay-per-view, `h` for showing HD | (empty)                          |
| `--country`        | Country code (default: `USA`) see [Allowed Country List](https://github.com/JCBird1012/zap2xml/wiki/Allowed-Country-List) for options                                              | USA                              |
| `--postalCode`     | Postal code of where shows are available. Only required for OTA as long as `country` and `lineupId` valid. Note for Zip Codes that begin with 0 put them in quotes `"014501"` | `-`                            |
| `--userAgent`      | Custom user agent string for HTTP requests.                                                                     | Uses random if not specified     |
| `--timezone`       | Timezone                                                                                                        | System default                   |
| `--outputFile`     | Output file name (default: xmltv.xml)                                                                           | xmltv.xml                        |
| `--appendAsterisk` | Add * after Program name labeled New and/or Live                                                                |                                  |
| `--mediaportal`    | List `<episode-num system="xmltv_ns">` tag first to display Season/Episode on Media Portal                      |                                  |
| `--nextpvr`        | List `<display name>2 WCBSDT</display name>` tag first to ease matching for NextPVR                             |                                  |
| `--sortname`       | Sort output alphabetically by CallSign. Default is Channel Number from lineup.                                  |                                  |
| `--stationid`      | Sort output by StationId. Default is Channel Number from lineup.                                                |                                  |
| `--config`         | Path to a YAML file defining multiple listings. See [Multi-Listing Config](https://github.com/JCBird1012/zap2xml/wiki/Multi-Listing-Config). |  |
| `--merge`            | Also combine every listing into one XMLTV file, deduplicating channels and programmes. See [Merging listings into one file](https://github.com/JCBird1012/zap2xml/wiki/Multi-Listing-Config#merging-listings-into-one-file). |                                  |
| `--mergeOutputFile`  | Output file name for the merged guide. Implies `--merge`.                                                       | merged.xml                       |
| `--mergeDedupe`      | Which record wins for a duplicate channel and start time: `first` or `last`.                                    | first                            |
| `--noKeepIndividual` | Write only the merged file, skipping each listing's own output file.                                            |                                  |