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

Add more options or run multiple lineups
This is an example running multiple lineups with various options:
```
node dist/index.js --country=USA --lineupId=USA-DITV501-X --timespan=48 --postalCode=10001 --outputFile=ditvnyc.xml
node dist/index.js --country=CAN --lineupId=CAN-0005995-X --timespan=120 --postalCode=E3B3W4 --appendAsterisk --outputFile=shawcan.xml
node dist/index.js --country=MEX --lineupId=MEX-OTA09400 --timespan=360 --postalCode=09400 --mediaportal --outputFile=mex09400ota.xml
```
You may also save the `outputFile` to another directory by including the path.

If you download multiple lineups a timeout between lineups to prevent being rate limited.
If you have multiple lineups you may also want to use https://github.com/jesmannstl/tvmerge to consolidate into a single file.

See [Scheduling](https://github.com/JCBird1012/zap2xml/wiki/Scheduling) to create a batch file with a scheduled task/cron job.
