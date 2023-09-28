Stream2segment is a program to download, process and visualize event-based seismic waveform data (segments). It is particularly dedicated and optimized to the task of managing huge amounts of relatively short segments. 

Stream2segment is primarily a command line application which can be used by opening a terminal and typing `s2s` or `stream2segment` followed by a specific command representing a specific tasks (type `s2s --help` for details). **For data download and visualization, the command line is the recommended way**

Before running any command below, if you installed the program in a Python virtual environment (*which you should*), remember to **activate the virtual environment first**. For instance, if the virtual environment is installed inside the package folder, move (`cd` on a terminal) to the stream2segment folder and type:
```
source env/bin/activate
```

<sub>When you're finished, type `deactivate` on the terminal to deactivate the current pythoin virtual environment and return to the global system defined Python</sub>



## Initializing

```
s2s init [OPTIONS] OUTDIR
```

Creates template files for launching download, processing and visualization. OUTDIR will be created if it does not exist.
This initial step creates in a specified directory the template files wich can be used to download, process and visualize data, including a
Jupyter notebook with examples. 

**All files are documented and can be easily customized, or used as template for custom processing and visualization**

## Downloading

Edit the `download.yaml` file created with `s2s init` (at least the DB path) and then run `s2s download` (`s2s download --help` for details). Terminal window excerpt of the download routine:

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

<details>
    <summary>Command details</summary>

The download routine can be started by editing the parameters of the `download config` and running the relative command. The routine fetches the requested events and then searches for stations and channels available (in case of network error, the data is fetched from the database, if any): the corresponding parameter accepts FDSN compliant URLs or the special words “eida” or “iris”. The search of channels can be tuned with a parameter controlling the minimum sampling rate and with constraint parameters (network, station, location and channel) which additionally accept the leading character “!” representing exclusion (e.g. “!A*”). Note that a station is internally uniquely identified by the tuple (network code, station code, start time), meaning that the same physical station closed and re-opened later is saved as two different station entities in our database (this also allows to handle the relative inventories separately, which might be different). Note also that the same station  might be returned by more than one station web service: when providing "eida", being EIDA a federated organization of data centers, a so-called [Routing Service](https://www.orfeus-eu.org/data/eida/webservices/routing/) is used to map each station to a single data center URL. In any other case, station duplicates might unfortunately always be returned: Stream2segment simply ignores duplicated stations, keeping only the first fetched from the web service, in case. Then, if a station (or channel) is found on the database, the database station (or channel) will be used as segment metadata. This behaviour can be changed with the "update_metadata" parameter, usually in conjunction with the "inventory" parameter, to overwrite existing stations (and channels) on the database, and optionally their inventories (see `download config` documentation for details): this might be handy, e.g., if you perform several downloads with different web services and you want to force duplicated stations and channels to be fetched and saved from a specific "trusted" web service among them.

With all the list of events and stations, for each event epicentre the program finds iteratively the nearby stations by means of a circle area (whose configurable radius can be constant or magnitude dependent), or an Annulus: this results in a list of potential segments to be downloaded. For any of these segments the time at which the segment event reaches the segment’s station (arrival time) is efficiently calculated by interpolation on a regular grid of distance and source depth and pre-computed (by means of obspy functions) travel times. The grid can be created with the command `s2s utils ttcreate` by setting model name, phases and a maximum error tolerance, or can be configured by supplying the name of one of four pre-computed grids. With the configurable (arrival time dependent) window every information is now available in order to download the waveform data segments from the relative data center URLs. Given the amount of data to fetch compared to station and event requests, this is the more demanding step. Therefore, stream2segment packs together all segments belonging to the same time-window and data center, and queries all segments at once, reducing the number of connections and running each request in a [parallel thread to further optimize blocking IO- operations](http://www.dabeaz.com/GIL/).

Even more important in this stage is a detailed tracking of the download results: massive downloads should be generally performed more than once with the same parameters set, as network problems which might be solved in a further download are likely to happen. For each requested waveform, stream2segment saves a code denoting the download state, either issued by the server (data center) or by reading all successfully received waveforms by means of an efficient diagnostic module originally implemented for [SeisComP3](https://www.seiscomp3.org/). This results in a broad and configurable spectrum of cases whereby it is possible to retry the download of already saved segments . The diagnostic also returns several information hold in the waveform header which a RDBMS can efficiently store to perform powerful segments selections in the processing phase: maxgap numsamples, data seed id, sample rate (which might differ from the one stored on the associated station’s channel), start time and end time. The last two parameters are particularly important: as the time window of the received segment data might not match the requested time window (RTW). All miniSEED records (chunk of data) outside the RTW will be discarded, avoiding saving useless data. The optional configurable last step is the download of the station inventories (xml format) which will be saved (compressed to optimize storage size) only for stations who have at least a downloaded segment with data. Depending on the configuration, already downloaded inventories will be skipped (the default) or overridden.

</details>


## Visualizing

After downloading, you can visualize data and meta-data in a browser GUI out-of-the-box (remotely as web portal or locally in the web browser) via the `s2s show` command:

```console
(env) user@sec48:s2s$ s2s show -d /Users/s2s/configs/download.yaml
```

where the `-d` option is the only required parameter and denotes the database URL, or, as in the example above, the download configuration with the URL in it.

But this is only half of the story: **the main advantage of the `show` command is a full customization of the GUI. For instance, with custom plots defined in the Python module `gui.py` (available with the command `s2s init`)**:

```console
(env) user@sec48:s2s$ s2s show -d /Users/s2s/configs/download.yaml  -p /Users/s2s/configs/gui.py
```

The Python module can be easily edited to include more user-defined plots in your GUI (just follow the simple instructions in it: basically, plot functions need only special Python decorators attached). In addition, an optional `config` in YAML syntax will define several parameters which will customize the GUI and will be available in any function of the relative Python module. The command `s2s init` also creates a `gui.yaml` file, so that the example above is equivalent to::
 
```console
(env) user@sec48:s2s$ s2s show  -d /Users/s2s/configs/download.yaml -p /Users/s2s/configs/gui.py -c /Users/s2s/configs/gui.yaml
```

Type `s2s show --help` for further details. Example of the output of the command above (opened in the user browser):

![The GUI](https://raw.githubusercontent.com/wiki/rizac/stream2segment/images/screenshot_gui.png)

A final possibility of the GUI is to allow **class labeling** (e.g. for supervised machine learning): just define your labels with the command `s2s db classlabel`, and those labels will appear in your GUI to annotate segments via checkbox controls (for ref., in the lower right corner of the figure above)


## Processing

The processing of data is by definition user-defined. Stream2segment tries not to "reinvent the wheel" but leaves users the preferred choice to work with the downloaded segment. However, in order to help users, it offers a Python notebook and a Python module, both created with `s2s init` which can be modified and used as your custom code, or simply used as tutorial in your custom code.

The Jupyter notebook is also available [online on a separate page of this wiki](./wiki/Using-Stream2segment-in-your-Python-code)  
The Python module (as of 2023, `paramtable.py`) can be run as a script (after opening the file and modifying at least the last part after "if __name__ == __main__" where some mandatory settings have to be input). 

**Although less intuitive than a Notebook, a Python module should be preferably used when the processing is heavy in terms of memory or time, because it runs without interfaces in pure Python and it features some s2s utilities such as better I/O with the DB, and display of progress bar + estimated time available**. E.g.:


```console
(env) user@sec48:s2s$ s2s python paramtable.py 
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

### Utilities

Alongside `s2s db classlabels` utility for creating class labels, stream2segment implements several other. You can always inspect them with the `s2s --help` command. For instance, users can inspect the downloaded data by creating user-defined HTML pages, as in the example below (`s2s dl stats` command):

![s2s dl stats](https://raw.githubusercontent.com/wiki/rizac/stream2segment/images/screenshot_stats_html.png)
