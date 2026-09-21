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

All other fields - `timespan`, `pref`, `userAgent`, `timezone`, `appendAsterisk`, `mediaportal`, `nextpvr`, `stationid`, `sortname` - can also be set from the CLI or environment and will override every listing in the YAML.

### Output files

Each listing must resolve to a unique `outputFile`. If two listings would write to the same file, the process exits with an error.

## Merging listings into one file

By default each listing writes its own file. Add a top-level `merge` block to also combine every listing into a single XMLTV file:

```yaml
listings:
  - name: "cable"
    lineupId: "USA-DITV751-X"
    postalCode: "80020"
    outputFile: "cable.xml"

  - name: "antenna"
    lineupId: "USA-OTA80020"
    postalCode: "80020"
    outputFile: "antenna.xml"

merge:
  enabled: true                   # optional, defaults to false
  outputFile: "merged.xml"        # optional, defaults to merged.xml
  keepIndividual: true            # optional, defaults to true
  dedupe: "first"                 # optional, first (default) or last
```

This is useful when a single player or DVR wants one guide file covering every lineup you fetch. Previously this required a separate merge tool as a second step.

`merge` is a top-level block alongside `defaults` and `listings` - it is a per-run setting, not a per-listing one, so it does not go inside `defaults`.

### Deduplication

Stations are often carried by more than one lineup, so merging always removes duplicates rather than concatenating the files:

- **Channels** are deduplicated by channel ID. A station in two lineups produces one `<channel>` element with its programmes pooled.
- **Programmes** are deduplicated by channel ID and start time.

Channel details are combined from every listing that carries the station, so a lineup missing `channelNo` inherits it from one that has it.

`dedupe` is the tiebreaker for when two listings describe the same channel and start time differently - a different title, description, or rating:

| Value | Behavior |
| ----- | -------- |
| `first` (default) | Keep the record from the listing that appears **earlier** in `listings` |
| `last` | Keep the record from the listing that appears **later** in `listings` |

Either value drops the same number of duplicates; only the surviving metadata changes. Order `listings` so your most trusted lineup comes first and leave `dedupe` at `first`.

### Keeping or skipping the individual files

`keepIndividual` defaults to `true`, so each listing's own file is still written alongside the merged one. Set it to `false` to write only the merged file.

The merged `outputFile` cannot be the same as a listing's `outputFile` while `keepIndividual` is `true`, since the two would overwrite each other. Doing so exits with an error.

### Overriding from the CLI or environment

The `merge` block can be overridden per run without editing the YAML, using `--merge`, `--mergeOutputFile`, `--mergeDedupe`, and `--noKeepIndividual`, or the `MERGE`, `MERGE_OUTPUT_FILE`, `MERGE_DEDUPE`, and `MERGE_KEEP_INDIVIDUAL` environment variables. To turn off a YAML `enabled: true` for one run, set `MERGE=false`.

Merging also works in single-listing mode, though with one listing the merged file is just a copy.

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

Output paths in the YAML are relative to the container's working directory, so point them at your mounted volume when merging:

```yaml
listings:
  - name: "cable"
    lineupId: "USA-DITV751-X"
    postalCode: "80020"
    outputFile: "/xmltv/cable.xml"

  - name: "antenna"
    lineupId: "USA-OTA80020"
    postalCode: "80020"
    outputFile: "/xmltv/antenna.xml"

merge:
  enabled: true
  outputFile: "/xmltv/merged.xml"
  keepIndividual: false
```
