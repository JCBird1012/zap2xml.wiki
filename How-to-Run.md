## Running the program

Gather the information necessary for the lineup you wish to download see [Command Line Arguments](https://github.com/JCBird1012/zap2xml?tab=readme-ov-file#command-line-arguments).

## Simple run in Terminal

Open your Command Prompt/Terminal and change to the zap2xml directory then run with to command line arguments for example:
```
cd /d path\to\zap2xml
node dist/index.js --country=USA --lineupId=YOUR_LINEUP_ID --timespan=15 --country=USA --postalCode=12345
```

This would return an EPG file xmltv.xml in your zap2xml directory (default) from your lineup specified in the US Zip Code 12345

## Advanced options

## Multiple lineups

To fetch multiple lineups in one run, use a YAML config file:

```
node dist/index.js --config=path/to/listings.yml
```

See [Multi-Listing Config](https://github.com/JCBird1012/zap2xml/wiki/Multi-Listing-Config) for the full YAML format, precedence rules, and Docker setup.

You may also save the `outputFile` to another directory by including the path.

If you have multiple lineups you may also want to use https://github.com/jesmannstl/tvmerge to consolidate into a single file.

See [Scheduling](https://github.com/JCBird1012/zap2xml/wiki/Scheduling) to create a batch file with a scheduled task/cron job.
