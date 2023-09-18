The lasergraph-timecode-importer is a commandline-interface tool.<br>
You can use this tool only with a terminal.

## Overview

The following codeblock shows the output of the help command (lasergraph-timecode-importer --help).
```bash
Usage: lasergraph-timecode-importer [OPTIONS] --address <IP-ADDRESS> --csv <FILE>

Options:
  -a, --address <IP-ADDRESS>  IP-Address of the Lasergraph DSP
  -p, --port <PORT>           TCP/IP port of the lasergraph DSP for remoting [default: 8210]
  -c, --csv <FILE>            Path to the CSV-file
  -e, --create-entry          Defines if entries should be created
  -s, --start-entry <ENTRY>   Defines the number of the first Entry [default: 0]
  -h, --help                  Print help
  -V, --version               Print version
```

## Parameters

There are two required parameters:
* address
* csv

### Address (required)

The address parameter must be set to the IP-Address of the target Lasergraph.

Example:
```bash
lasergraph-timecode-importer --address 10.0.0.50
```

### Port

The port parameter can be set to the tcp/ip port of the target Lasergraph.<br>
This shouldn't be neccessary since there is commonly no need to change the default TCP/IP port on the Lasergraph.

Example:
```bash
lasergraph-timecode-importer --port 8000
```

### CSV (required)

The csv parameter must be set to the path of the csv-file that holds the timestamps.

Example (Linux):
```bash
lasergraph-timecode-importer --csv /path/to/file.csv
```
Example (Windows):
```powershell
lasergraph-timecode-importer --csv C:\path\to\file.csv
```

### Create-entry 

If the create-entry parameter is appended to the command, the lasergraph-timecode-importer will create an Entry for each timestamp and add the entries to the timescript.

Example:
```bash
lasergraph-timecode-importer --create-entry
```

### Start-entry 

This parameter only takes affect when --create-entry is defined.<br>
You can specify a number where the entries will start. E.g. if you define 50, the first entry that will be created is entry 50. The next one 51 and so on.

Example:
```bash
lasergraph-timecode-importer --start-entry 50
```

## Examples

* Import just the timestamps to from the csv-file (/path/to/file.csv) to the target lasergraph (10.0.0.50):
```bash
lasergraph-timecode-importer --address 10.0.0.50 --csv /path/to/file.csv
```

* Import the timestamps to from the csv-file (/path/to/file.csv) to the target lasergraph (10.0.0.50) and create the corresponding entries:
```bash
lasergraph-timecode-importer --address 10.0.0.50 --csv /path/to/file.csv --create-entry
```

* Import the timestamps to from the csv-file (/path/to/file.csv) to the target lasergraph (10.0.0.50) and create the corresponding entries, starting with entry 50:
```bash
lasergraph-timecode-importer --address 10.0.0.50 --csv /path/to/file.csv --create-entry --start-entry 50
```