Stream2segment is a program to download, process and visualize event-based seismic waveform data (segments). It is particularly dedicated and optimized to the task of managing huge amounts of relatively short segments. 

Stream2segment is based on template files. Hereafter, we will refer to:

 * `download config` (file name convention: `download.yaml`): the file used to define the parameters for the download subroutine, including the database URL where to save the data. Currently supported are PostgreSQL (installable locally or remotely) and SQLite, which saves all data in a single portable local file
  * `processing module` (file name convention: `processing.py`): the Python file where the user implements the Python code of the processing subroutine for a single segment, and optionally the functions displaying user-defined plots in the GUI
  * `processing config` (file name convention: `processing.yaml`): the (optional) configuration file of the `processing module` where the user implements all parameters needed to be passed therein (including which segments to process)

All configuration files are in YAML syntax, a human-readable data serialization language. Both download and processing subroutines feature a logging system printing relevant information to file or database, can be gracefully stopped at any moment with the CTRL+C key (in the download phase, a further download with the same parameter set will start from the beginning, but segments downloaded before the interruption will not be downloaded again). Finally, both download and processing subroutines display a progress bar with the available remaining time (more reliable during processing than during download, but nevertheless very useful for a rough estimation also in the latter case). In a potentially days long execution, these features are particularly useful.

Stream2segment is a command line application invokable by opening a terminal and typing `s2s` or `stream2segment` followed by a specific command representing a specific tasks (`s2s download`, `s2s process` and so on). The list of available commands are described below.

Before running any command below, if you installed the program in a Python virtual environment (*hopefully you did*), remember to **activate the virtual environment first**. For instance, if the virtual environment is installed inside the package folder, move (`cd` on a terminal) to the stream2segment folder and type:
```
source env/bin/activate
```

<sub>When you're finished, type `deactivate` on the terminal to deactivate the current pythoin virtual environment and return to the global system defined Python</sub>



## Initializing

<details>
  <summary>Command details</summary>

  ```
s2s init [OPTIONS] OUTDIR

  Creates template files for launching download, processing and visualization. OUTDIR will be created if
  it does not exist

Options:
  --help  Show this message and exit.
```
</details>

The initial step is to create in a specified directory the template files. The specific command will generate one jupyter notebook with examples, one `download config` and two `processing module`s (with their `processing config`s) for two common cases of processing (in future versions, we plan to increase the amount of processing files in order to increase the use case coverage). Any implementation detail not mentioned in this section is provided in the template files. 

## Downloading

```console
(env) user@sec48:s2s$ s2s download -c /Users/stream2segment/configs/download.yaml

STEP 1 of 7: Fetching events
Db table 'web_services': 1 new row inserted (no sql error)
Request seems to be too large, splitting into sub-requests
 ●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●● 100%
Db table 'events': 1212 new rows inserted (no sql error)

STEP 2 of 7: Fetching data-centers
Db table 'data_centers': 1 new row inserted (no sql error)

STEP 3 of 7: Fetching stations and channels from 1 data-center
 ●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●● 100%
Db table 'stations': 20 new rows inserted (no sql error)
Db table 'channels': 117 new rows inserted (no sql error)

STEP 4 of 7: Selecting stations within search area from 1212 events
 ●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●●● 100%

STEP 5 of 7: 127569 segments found. Checking already downloaded segments

STEP 6 of 7: Downloading 127569 segments (open data only) and saving to db
 ●●●●○○○○○○○○○○○○○○○○○○○○○○○○○○○○○○○○  12%  07:17:04
```
Terminal window excerpt of the download routine (command `s2s download`)

***

<details>
   <summary>Command details</summary>

```console
(env) user@sec48:s2s$ s2s download --help
Usage: s2s download [options]

  Download waveform data segments and their metadata on a SQL database. NOTE: The
  config file (-c option, see below) is the only required option. All other
  options, if provided, will overwrite the corresponding value in the config file
  (when providing negative numbers through the command line, you might need to
  escape the minus sign)

Options:

  -c, --config FILE
  The path to the configuration file in yaml format
  (https://learn.getgrav.org/advanced/yaml).  [required]

  -d, --dburl TEXT
  Database URL where to save data (currently supported are SQLite and Postgres).
  We suggest sqlite for small to medium data sizes or enough system RAM (as a
  rule of thumb: less than a million segments, and/or more than 8GB of RAM) and
  postgres otherwise (note that with postgres, the database must have been
  created beforehand). If sqlite, just write the path to your local file prefixed
  with 'sqlite:///' (e.g., 'sqlite:////home/myfolder/db.sqlite'): non-absolute
  paths will be relative to the config file path. If non-sqlite, the syntax is:
  dialect+driver://username:password@host:port/database E.g.:
  postgresql://smith:Hw_6,@mymachine.example.org/mydb (for info see:
  http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls)

  -es, --eventws TEXT
  The event catalog in form of URL (event web service) or local file path. The
  events list returned by the URL or in the supplied file must be formatted as
  specified in https://www.fdsn.org/webservices/FDSN-WS-
  Specifications-1.2.pdf#page=16 or in isf format
  (http://www.isc.ac.uk/standards/isf/download/isf.pdf), although the latter has
  limited support in this program (e.g., comments are not recognized. Use at your
  own risk). IMPORTANT: when providing a file, the file name (not the full path)
  will be used as catalog identifier: renaming the file and downloading again on
  the same database will result in the events and their segments being saved
  twice, most likely unnecessarily.

  -s, --start, --starttime DATE or DATETIME
  Limit to events / data centers / station / channels on or after the specified
  start time. Specify an ISO-formatted date or date-time string, or an integer
  >=0 to denote the number of days before today at midnight, e.g., start=1 and
  end=0 means: fetch events occurred yesterday

  -e, --end, --endtime DATE or DATETIME
  Limit to events / data centers / station / channels on or before the specified
  end time. Specify an ISO formatted date or date-time string, or an integer >=0
  to denote the number of days before today at midnight, e.g., start=1 and end=0
  means: fetch events occurred yesterday

  -n, --network, --networks, --net TEXT
  Limit the search to the specified networks (see 'channel' parameter for
  details)

  -z, --station, --stations, --sta TEXT
  Limit the search to the specified stations (see 'channel' parameter for
  details)

  -l, --location, --locations, --loc TEXT
  Limit the search to the specified locations (see 'channel' parameter for
  details)

  -k, --channel, --channels, --cha TEXT
  Limit the search to the specified channels (if missing, defaults to '*', i.e.
  fetch all channels). For info see https://www.fdsn.org/webservices/FDSN-WS-
  Specifications-1.2.pdf. You can also filter out specific channels by placing
  the special character "!" in front of them. This is a non standard FDSN syntax
  implemented in this program only, and thus will be applied after the list of
  channels is obtained. Consequently, pay attention to inconsistencies such as
  "!B*,BHZ" that will first fetch all channels "BHZ" and then remove ("!") all
  channels starting with "B" ("B*"), causing no channel to be selected.

  -msr, --min-sample-rate FLOAT
  Limit the search to channels with at least the following sample rate (in Hz).
  The relative segments will most likely (but not always) match the channel
  sample rate. Set to 0 or negative number to ignore the sampling rate

  -ds, --dataws TEXT
  List of URLs for downloading waveform data (data web services). All URLs must
  be FDSN-compliant (e.g.: https://service.iris.edu/fdsnws/dataselect/1/query).
  You can also type two special values: 1) "iris" (Incorporated Research
  Institutions for Seismology), shortcut for the URL above or 2) "eida", shortcut
  for several nodes - or data centers - of the European Integrated Data Archive.
  Being FDSN compliant, all URLs are also used to fetch automatically the
  stations and channels necessary for the waveforms download. This means that
  when providing several URLs, station conflicts (e.g., the same station code
  returned by more than one URL) might happen. The program tries to resolve
  conflicts with a Routing service (for EIDA URLs) or by checking if the station
  URL is saved on the database from a previous download. HOWEVER, PLEASE NOTE
  that unresolved conflicts - albeit rare - will cause the station to be
  discarded (the user will be notified in the log file) and all its available
  waveforms not to be downloaded  [multi-param: can be provided several times]

  -t, --traveltimes-model TEXT
  The model to asses the travel time of a wave from the event location to a
  station location, which will be used to get the segment arrival time (travel
  time + event time) and eventually the segment time window to download (see also
  `timespan`). Type one of the 4 built-in models: ak135_ttp+: ak135 model for all
  ttp+ phases (P wave arrivals) ak135_tts+: ak135 model for all tts+ phases (S
  wave arrivals) iasp91_ttp+: iasp91 model for all ttp+ phases (P wave arrivals)
  iasp91_tts+: iasp91 model for all tts+ phases (S wave arrivals)

  -w, --timespan FLOAT...
  The segment's time span (i.e., the data time window to download): specify two
  floats denoting the minutes to account for before and after the calculated
  arrival time (negative numbers are allowed). Note that 3.5 means 3 minutes 30
  seconds, and that each segment window will be eventually rounded to the nearest
  second.

  -u, --update-metadata [true|false|only]
  Update segments metadata, i.e., overwrite the data of already saved stations
  and channels, such as e.g., the channels sample rate, or the station
  inventories (see also ‘inventory’ parameter). On a subsequent download, you can
  also provide "only" as value (without quotes) to update metadata only, skipping
  events and waveform download: in this case the only parameters used will be
  'dataws' (to get the station web service(s)) and 'inventory' (to optionally re-
  download and save all station inventories).

  -r1, --retry-url-err
  Retry already downloaded segments if the database reports that the previous
  attempt was unsuccessful because of a general URL error (e.g., no internet
  connection, timeout, ...)

  -r2, --retry-mseed-err
  Retry already downloaded segments if the database reports that the previous
  attempt was unsuccessful because the waveform data was malformed, i.e. is not
  readable as MiniSeed

  -r3, --retry-seg-not-found
  Retry already downloaded segments if the database reports that the previous
  attempt was unsuccessful because no data could be found. This typically happens
  when a single request of several waveform segments to a server gets in response
  only some of them, with no clue about the missing ones, which are then "marked"
  as "not found"

  -r4, --retry-client-err
  Retry already downloaded segments if the database reports that the previous
  attempt was unsuccessful because of a client (i.e., stream2segment) request
  error

  -r5, --retry-server-err
  Retry already downloaded segments if the database reports that the previous
  attempt was unsuccessful because of a server (see `dataws`) response error

  -r6, --retry-timespan-err
  Retry already downloaded segments if the database reports that the previous
  attempt was unsuccessful because received data was completely outside the
  requested time window (see 'timespan' for details)

  -i, --inventory
  Download station inventories (xml format). Already saved inventories will be
  overwritten according to ‘update_metadata’

  -minlat, --minlatitude FLOAT
  (event search parameter) Limit to events with a latitude larger than or equal
  to the specified minimum

  -maxlat, --maxlatitude FLOAT
  (event search parameter) Limit to events with a latitude smaller than or equal
  to the specified maximum

  -minlon, --minlongitude FLOAT
  (event search parameter) Limit to events with a longitude larger than or equal
  to the specified minimum

  -maxlon, --maxlongitude FLOAT
  (event search parameter) Limit to events with a longitude smaller than or equal
  to the specified maximum

  --mindepth FLOAT
  (event search parameter) Limit to events with depth more than the specified
  minimum

  --maxdepth FLOAT
  (event search parameter) Limit to events with depth less than the specified
  maximum

  -minmag, --minmagnitude FLOAT
  (event search parameter) Limit to events with a magnitude larger than the
  specified minimum

  -maxmag, --maxmagnitude FLOAT
  (event search parameter) Limit to events with a magnitude smaller than the
  specified maximum

  --print-config-only
  Do not execute any download, but print the final YAML created by merging the
  provided yaml file with the command line parameters (default False when
  missing)

  --help
  Show this message and exit.
```
</details>

The download routine can be started by editing the parameters of the `download config` and running the relative command. The routine fetches the requested events and then searches for stations and channels available (in case of network error, the data is fetched from the database, if any): the corresponding parameter accepts FDSN compliant URLs or the special words “eida” or “iris”. The search of channels can be tuned with a parameter controlling the minimum sampling rate and with constraint parameters (network, station, location and channel) which additionally accept the leading character “!” representing exclusion (e.g. “!A*”). Note that a station is internally uniquely identified by the tuple (network code, station code, start time), meaning that the same physical station closed and re-opened later is saved as two different station entities in our database (this also allows to handle the relative inventories separately, which might be different). Note also that the same station  might be returned by more than one station web service: when providing "eida", being EIDA a federated organization of data centers, a so-called [Routing Service](https://www.orfeus-eu.org/data/eida/webservices/routing/) is used to map each station to a single data center URL. In any other case, station duplicates might unfortunately always be returned: Stream2segment simply ignores duplicated stations, keeping only the first fetched from the web service, in case. Then, if a station (or channel) is found on the database, the database station (or channel) will be used as segment metadata. This behaviour can be changed with the "update_metadata" parameter, usually in conjunction with the "inventory" parameter, to overwrite existing stations (and channels) on the database, and optionally their inventories (see `download config` documentation for details): this might be handy, e.g., if you perform several downloads with different web services and you want to force duplicated stations and channels to be fetched and saved from a specific "trusted" web service among them.

With all the list of events and stations, for each event epicentre the program finds iteratively the nearby stations by means of a circle area (whose configurable radius can be constant or magnitude dependent), or an Annulus: this results in a list of potential segments to be downloaded. For any of these segments the time at which the segment event reaches the segment’s station (arrival time) is efficiently calculated by interpolation on a regular grid of distance and source depth and pre-computed (by means of obspy functions) travel times. The grid can be created with the command `s2s utils ttcreate` by setting model name, phases and a maximum error tolerance, or can be configured by supplying the name of one of four pre-computed grids. With the configurable (arrival time dependent) window every information is now available in order to download the waveform data segments from the relative data center URLs. Given the amount of data to fetch compared to station and event requests, this is the more demanding step. Therefore, stream2segment packs together all segments belonging to the same time-window and data center, and queries all segments at once, reducing the number of connections and running each request in a [parallel thread to further optimize blocking IO- operations](http://www.dabeaz.com/GIL/).

Even more important in this stage is a detailed tracking of the download results: massive downloads should be generally performed more than once with the same parameters set, as network problems which might be solved in a further download are likely to happen. For each requested waveform, stream2segment saves a code denoting the download state, either issued by the server (data center) or by reading all successfully received waveforms by means of an efficient diagnostic module originally implemented for [SeisComP3](https://www.seiscomp3.org/). This results in a broad and configurable spectrum of cases whereby it is possible to retry the download of already saved segments . The diagnostic also returns several information hold in the waveform header which a RDBMS can efficiently store to perform powerful segments selections in the processing phase: maxgap numsamples, data seed id, sample rate (which might differ from the one stored on the associated station’s channel), start time and end time. The last two parameters are particularly important: as the time window of the received segment data might not match the requested time window (RTW). All miniSEED records (chunk of data) outside the RTW will be discarded, avoiding saving useless data. The optional configurable last step is the download of the station inventories (xml format) which will be saved (compressed to optimize storage size) only for stations who have at least a downloaded segment with data. Depending on the configuration, already downloaded inventories will be skipped (the default) or overridden.

<!--
## Processing

```console
(env) user@sec48:s2s$ s2s process -p /Users/s2s/configs/process.py -c /Users/s2s/configs/process.yaml -d /Users/s2s/configs/download.yaml -mp /Users/s2s/output.hdf
╔════════════════════════════════════════════════════════════════════╗
║ Input database:      postgresql://user:***@host/db_name            ║
║ Processing function: /Users/s2s/configs/process.py:main            ║
║ Config. file:        /Users/s2s/configs/process.yaml               ║
║ Log file:            /Users/s2s/output.hdf.2019-12-02T11:25:04.log ║
║ Output file:         /Users/s2s/output.hdf                         ║
╚════════════════════════════════════════════════════════════════════╝
Fetching segments to process (please wait)
116247 segment(s) found to process

 ●●○○○○○○○○○○○○○○○○○○○○○○○○○○○○○○○○○○   2%  18:40:43
```
Terminal window excerpt of the processing routine (command `s2s process`)

***

<details>
   <summary>Command details</summary>

```console
(env) user@sec48:s2s$ s2s process --help
Usage: s2s process [options] [OUTFILE]

  Process downloaded waveform data segments via a custom python file and a
  configuration file.

  [OUTFILE] (optional): the path of the tabular file (CSV or HDF) where the
  output of the user-defined processing function will be written to (generally,
  one row per processed segment. If this argument is missing, then any output of
  the processing function will be ignored). The tabular format will be inferred
  from the file extension provided (.h5, .hdf5, .hdf for HDF files, anything
  else: CSV). All information, errors or warnings will be logged to the file
  [OUTFILE].[now].log (where [now] denotes the execution date and time. If no
  output file is provided, [OUTFILE] will be replaced with [pyfile])

Options:

  -d, --dburl TEXT or PATH
  Database URL where data has been saved. It can also be the path of a YAML file
  with the property 'dburl' (e.g., the config file used for downloading).
  WARNING: if the URL contains passwords it is safer to use a file instead of
  typing the URL on the terminal  [required]

  -c, --config FILE
  The path to the configuration file in yaml format
  (https://learn.getgrav.org/advanced/yaml).  [required]

  -p, --pyfile FILE
  The path to the Python file where the user-defined processing function is
  implemented. The function will be called iteratively on each segment selected
  in the config file  [required]

  -f, --funcname TEXT
  The name of the user-defined processing function in the given python file.
  Defaults to 'main' when missing

  -a, --append
  Append results to the output file (this flag is ignored if no output file is
  provided. The output file will be scanned to detect already processed segments
  and skip them: for huge files, this might be time-consuming). When missing, it
  defaults to false, meaning that an output file, if provided, will be
  overwritten if it exists

  --no-prompt
  Do not prompt the user when attempting to overwrite an existing output file.
  This flag is false by default, i.e. the user will be asked for confirmation
  before overwriting an existing file. This flag is ignored if no output file is
  provided, or the 'append' flag is given

  -mp, --multi-process
  Use parallel sub-processes to speed up the execution. When missing, it defaults
  to false

  -np, --num-processes INTEGER
  The number of sub-processes. If missing, it is set as the the number of CPUs in
  the system. This option is ignored if --multi-process is not given

  --logfile TEXT
  The path of the log file to record processing information such as skipped
  segments errors. When missing, it is set as the output file path suffixed with
  a timestamp to avoid conflicts and extension '.log' (if no output file is
  given, the Python file is used as base path). Provide 'skip' (with no quotes)
  to disable logging

  --help
  Show this message and exit.
```
</details>

Once downloaded, data can be processed by invoking the relative command (see above for details) which needs a user-defined `processing config` and a `processing module`, usually created by editing the  template files.

The `processing config` accepts any kind of parameter to configure the execution, including the selection of suitable segments via a parameter named `segment_select` which accepts a list of fields (the columns of each segment database row and related tables, e.g. channel, station, data center, event), associated to a value given in simple string expression, which will be converted by the program in the corresponding SQL syntax.

The `processing module` is a Python module with a single mandatory function:

```
def main(segment, config)
```

which will define the code to be executed on each selected segment. If the optional `output_file` argument is provided, the function might return a list or dictionary of values which will be written as row of the CSV/HDF file. Nevertheless, there are no restrictions on what can be implemented: the idea of the `processing module` is simply to release the user from all unnecessary burden, and provide the flexibility of RDBMS with no need of SQL knowledge. Everything implemented in the `processing config` is exposed to the user via the `config` argument in the form of a Python dictionary, whereas the `segment` argument is a simple Python object representing the currently processed segment: for details, see [the segment object](https://github.com/rizac/stream2segment/wiki/the-segment-object).

A documented list of all these properties is provided in all templates generated with [`s2s init`](#Initializing). Stream2segment implements also several math utilities and functions, which can be listed and printed on the screen via the command [`s2s utils mathinfo`](#Utilities). All functions are a complement to the rich set of utilities of the ObsPy library (installed with the package). The user can also execute the whole process subroutine into several Python sub-processes to fully leverage multiple processors on a given machine.

-->

## Visualizing

```console
(env) user@sec48:s2s$ s2s show -p /Users/s2s/configs/process.py -c /Users/s2s/configs/process.yaml -d /Users/s2s/configs/download.yaml
(env) user@sec48:s2s$ s2s show -d /Users/s2s/configs/download.yaml
```
Terminal window commands for showing the GUI in the user's browser (see image below). Top command: show customized GUI. Bottom command: show simple GUI (This might be fine for a quick database inspection but time consuming for massive databases)

***

<details>
<summary>Command details</summary>

```
(env) user@sec48:s2s$ s2s show --help
Usage: s2s show [options]

  Show waveform plots and metadata in the browser, customizable with user-defined
  configuration and custom Plots

Options:

  -d, --dburl TEXT or PATH
  Database URL where data has been saved. It can also be the path of a YAML file
  with the property 'dburl' (e.g., the config file used for downloading).
  WARNING: if the URL contains passwords it is safer to use a file instead of
  typing the URL on the terminal  [required]

  -c, --configfile FILE
  Optional: The path to the configuration file in yaml format
  (https://learn.getgrav.org/advanced/yaml).

  -p, --pyfile FILE
  Optional: The path to the Python file with the plot functions implemented

  --help
  Show this message and exit.
```
</details>

Stream2segment can also visualize processed (or raw) data and meta-data in a GUI (remotely as web portal or locally in the web browser) with any kind of user-implemented plots. The visualization subroutine is somehow related to the processing, as in many cases a user might want to use it to debug or inspect the processing results. Therefore, the GUI can be opened via the relative command (see above for details) with the same arguments used for processing.

***

![The GUI](https://geofon.gfz-potsdam.de/software/stream2segment/processgui.png)
The GUI (image linked from https://geofon.gfz-potsdam.de/software/stream2segment/)

***

In this case, `processing module` will define the the plots to be visualized via a decorator `@gui.plot` attachable to any user-defined function, and an optional pre-processing function via the decorator `@gui.preprocess`. Both functions share the same signature of the `main` function defined above and should return data displayable as a plot (e.g., numeric arrays).

The `processing config` will define several parameters which will customize the GUI: e.g., define the segment's signal and noise windows, or the labels (displayed via check boxes) for annotating segments in the framework of supervised machine learning applications, or to simply assign categories which will be saved to the database and can be then selected to process segments subsets).

## Utilities

Finally, stream2segment implements several utilities whose commands are detailed below, with the
main `s2s --help` command

<details>
<summary>Command details</summary>

```console
(env) user@sec48:s2s$ s2s show --help
Usage: s2s  [command] [args]...

Stream2segment is a program to download, process, visualize or annotate massive
  amounts of event-based seismic waveform segments and their metadata.

Commands:

  init
  Usage: s2s init [options] OUTDIR
  Create working example files with documentation to start downloading and
  processing data

  download
  Usage: s2s download [options]
  Download waveform data segments saving data into an SQL database

  process
  Usage: s2s process [options] [OUTFILE]
  Process downloaded waveform data segments by executing custom code on a user-
  defined selection of segments

  show
  Usage: s2s show [options]
  Show waveform plots and metadata in the browser

  dl
  Downloaded data analysis and inspection (command group). Subcommands:

    stats
    Usage: s2s dl stats [options] [DOWNLOAD_INDICES]...
    Produce download statistics in either plain text or html format

    summary
    Usage: s2s dl summary [options] [DOWNLOAD_INDICES]...
    Show short summary of the given download execution(s)

    log
    Usage: s2s dl log [options] [DOWNLOAD_INDICES]...
    Show the log file content of the given download execution(s)

    config
    Usage: s2s dl config [options] [DOWNLOAD_INDICES]...
    Show the YAML config of the given download execution(s)

  db
  Database management (command group). Subcommands:

    drop
    Usage: s2s db drop [options]
    Drop (delete) download executions and all associated segments

    classlabel
    Usage: s2s db classlabel [options]
    Add/rename/delete class labels from the database
```
</details>

***

![The dynamic HTML page produced with the `s2s dl stats` command](https://geofon.gfz-potsdam.de/software/stream2segment/s2s_dinfogui.png)
The dynamic HTML page produced with the `s2s dl stats` command (image linked from https://geofon.gfz-potsdam.de/software/stream2segment/)

***