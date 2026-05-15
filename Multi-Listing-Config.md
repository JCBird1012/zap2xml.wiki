# Multi-Listing YAML Config

Use `--config=path/to/listings.yml` (or the `CONFIG_FILE` environment variable) to fetch multiple TV lineups in a single run instead of running separate instances.

## Precedence

Settings are resolved in this order, from highest to lowest priority:

1. CLI flags
2. Environment variables
3. Per-listing values in the YAML file
4. `defaults` block in the YAML file
5. Built-in defaults

## YAML structure

```yaml
defaults:                         # optional section
  timespan: "72"                  # optional, overridable per listing
  timezone: "America/New_York"    # optional, overridable per listing
  appendAsterisk: true            # optional, overridable per listing
  mediaportal: false              # optional, overridable per listing
  nextpvr: false                  # optional, overridable per listing

listings:
  - name: "atlanta"               # optional
    lineupId: "USA-GA42500-X"
    country: "USA"                # optional, defaults to USA
    postalCode: "30309"           # optional, required for OTA
    outputFile: "atlanta.xml"

  - name: "ottawa"                # optional
    lineupId: "CAN-0008861-X"
    country: "CAN"
    postalCode: "K1A0B1"          # optional, required for OTA
    outputFile: "ottawa.xml"
    timezone: "America/Toronto"   # overrides default for this listing only
    timespan: "48"                # overrides default for this listing only
```

Any field can appear in `defaults`, in a listing block, or both. A listing-level value overrides the same field in `defaults`.

### Listing-specific fields

`lineupId`, `country`, `postalCode`, and `outputFile` must come from the YAML file. Passing any of these on the CLI alongside `--config` is an error.

### Global overrides

All other fields — `timespan`, `pref`, `userAgent`, `timezone`, `appendAsterisk`, `mediaportal`, `nextpvr`, `stationid`, `sortname` — can also be set from the CLI or environment and will override every listing in the YAML.

### Output files

Each listing must resolve to a unique `outputFile`. If two listings would write to the same file, the process exits with an error.

## Using Docker

Mount your YAML file into the container and point `CONFIG_FILE` at it:

**docker run:**
```sh
docker run -d --name zap2xml \
  -v /path/to/listings.yml:/config/listings.yml:ro \
  -v /path/to/output:/xmltv \
  -e CONFIG_FILE=/config/listings.yml \
  ghcr.io/JCBird1012/zap2xml:latest
```

**Docker Compose:**
```yaml
services:
  zap2xml:
    container_name: zap2xml
    image: ghcr.io/JCBird1012/zap2xml:latest
    environment:
      CONFIG_FILE: /config/listings.yml
    volumes:
      - ./listings.yml:/config/listings.yml:ro
      - ./xmltv:/xmltv
    restart: unless-stopped
```

`SLEEP_TIME` (the delay between runs, default 21600 seconds) is still set as an environment variable alongside `CONFIG_FILE`.
