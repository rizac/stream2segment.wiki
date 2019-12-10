Here are few examples on how to access the database in your Python code and/or
Jupyter Notebook. The code snippet below is copied from the file 'jupyter.example.ipynb' available in the directory created via `s2s init`.
For a list of all attributes of a Segment, which also make the segments selection so powerful and unique, see [Segment attribute list section](#segment-attributes-list)

```python
# Create the database path.
import os
# In the example below we will use the sqlite database related to a
# file in 'jupyter folder' (test database with only 2 segments)
# The dbpath is then built inserting 'sqlite:///' before the file path.
# If using postgres, the db path is a simple string denoting the
# database address and not a file path.
dbpath = os.path.abspath(os.path.join(os.getcwd(), 'jupyter.example.db'))
assert os.path.isfile(dbpath)
dbpath = 'sqlite:///' + dbpath

# Create the Database session (SQLALchemy session):
from stream2segment.process.db import get_session
session=get_session(dbpath)
# TEST: query all segments and count them (uncomment only if you want to check):
# print("%d segments on the database" % session.query(Segment).count())
```


```python
# Select segments to process
from stream2segment.process.db import Segment
from stream2segment.io.db.sqlevalexpr import exprquery

segment_select = {
  'has_data': 'true',
  'maxgap_numsamples': '[-0.5, 0.5]',
  'event_distance_deg': '[20, 90]'
  # missing_data_sec: '<120'
  # missing_data_ratio: '<0.5'
  # id: '<300'
  # event.time: "(2014-01-01T00:00:00, 2014-12-31T23:59:59)"
  # event.latitude: "[24, 70]"
  # event.longitude: "[-11, 24]"
}

# Create a query Object (an iterable of Segment objects, see notebook cell at the end)
query = exprquery(session.query(Segment), segment_select)
# TEST: query all segments and count them (uncomment only if you want to check):
# print("%d segments on the database" % query.count())
```


```python
# Example 1: Iterate over all segments
for segment in query:
    # custom process here (Simple example: print Segment string representation:
    # look at the attributes ('columns') and related Objects ('relationships')
    print(str(segment) + "\n")
# close the database session:
session.close()

```

<details>
<summary>See output</summary>

    Segment
     columns (17 of 17 loaded):
      id: 1
      event_id: 1
      channel_id: 2
      datacenter_id: 1
      data_seed_id: GE.RUE..BHZ
      event_distance_deg: 88.40960422432707
      data: b'808468D RUE    BHZGE\x07\xe1\x00\xfb\x05\x00\x00\x00\x13V ... (showing first 30 characters only)'
      download_code: 200
      start_time: 2017-09-08T05:00:00.495000
      arrival_time: 2017-09-08T05:02:05.252870
      end_time: 2017-09-08T05:04:12.245000
      sample_rate: 20.0
      maxgap_numsamples: 0.0
      download_id: 2
      request_start: 2017-09-08T05:00:05
      request_end: 2017-09-08T05:04:05
      queryauth: False
     relationships (0 of 6 loaded):
      event
      channel
      station
      classes
      datacenter
      download
    
    Segment
     columns (17 of 17 loaded):
      id: 2
      event_id: 1
      channel_id: 1
      datacenter_id: 1
      data_seed_id: GE.MTE..BHZ
      event_distance_deg: 77.53363626270473
      data: b'609801D MTE    BHZGE\x07\xe1\x00\xfb\x04:1\x00\x03\xb6 ... (showing first 30 characters only)'
      download_code: 200
      start_time: 2017-09-08T04:58:49.095000
      arrival_time: 2017-09-08T05:01:09.111579
      end_time: 2017-09-08T05:03:10.345000
      sample_rate: 20.0
      maxgap_numsamples: 0.0
      download_id: 2
      request_start: 2017-09-08T04:59:09
      request_end: 2017-09-08T05:03:09
      queryauth: False
     relationships (0 of 6 loaded):
      event
      channel
      station
      classes
      datacenter
      download
</details>

```python
# Example 2: Iterate over all segments with lazy load
# For large datasets, loading all Segment attributes into memory might be an overhead,
# especially if you need only some of them. The drawback is that the access to any of
# the Segment attributes will force a further query to the database. This might be time consuming
# (especially if the database is located remotely on some machine using PostrgresSQL)

from sqlalchemy.orm import load_only

for segment in query.options(load_only(Segment.id)):
    # custom process here (Simple example: print Segment string representation:
    # look at the attributes ('columns') and see that only 'id' shows up
    print(str(segment) + "\n")
# close the datbase session:
session.close()
```

<details>
<summary>See output</summary>

    Segment
     columns (1 of 17 loaded):
      id: 1
      event_id
      channel_id
      datacenter_id
      data_seed_id
      event_distance_deg
      data
      download_code
      start_time
      arrival_time
      end_time
      sample_rate
      maxgap_numsamples
      download_id
      request_start
      request_end
      queryauth
     relationships (0 of 6 loaded):
      event
      channel
      station
      classes
      datacenter
      download
    
    Segment
     columns (1 of 17 loaded):
      id: 2
      event_id
      channel_id
      datacenter_id
      data_seed_id
      event_distance_deg
      data
      download_code
      start_time
      arrival_time
      end_time
      sample_rate
      maxgap_numsamples
      download_id
      request_start
      request_end
      queryauth
     relationships (0 of 6 loaded):
      event
      channel
      station
      classes
      datacenter
      download
    
</details>


```python
# Example 3: Related Objects are "lazy loaded":
for segment in query:
    # custom process here (Simple example: print Segment string representation:
    # look at the related Objects ('relationships'): 0 of 6 loaded
    print(str(segment) + "\n")
    # Now access the segment's station, either via `segment.station` or by using
    # segment.stream
    segment.station
    # and look now at the related objects (1 of 6 loaded):
    print(str(segment) + "\n")
    # exit: just show the example for the first segment
    break
session.close()
```

<details>
<summary>See output</summary>

    Segment
     columns (17 of 17 loaded):
      id: 1
      event_id: 1
      channel_id: 2
      datacenter_id: 1
      data_seed_id: GE.RUE..BHZ
      event_distance_deg: 88.40960422432707
      data: b'808468D RUE    BHZGE\x07\xe1\x00\xfb\x05\x00\x00\x00\x13V ... (showing first 30 characters only)'
      download_code: 200
      start_time: 2017-09-08T05:00:00.495000
      arrival_time: 2017-09-08T05:02:05.252870
      end_time: 2017-09-08T05:04:12.245000
      sample_rate: 20.0
      maxgap_numsamples: 0.0
      download_id: 2
      request_start: 2017-09-08T05:00:05
      request_end: 2017-09-08T05:04:05
      queryauth: False
     relationships (0 of 6 loaded):
      event
      channel
      station
      classes
      datacenter
      download
    
    Segment
     columns (17 of 17 loaded):
      id: 1
      event_id: 1
      channel_id: 2
      datacenter_id: 1
      data_seed_id: GE.RUE..BHZ
      event_distance_deg: 88.40960422432707
      data: b'808468D RUE    BHZGE\x07\xe1\x00\xfb\x05\x00\x00\x00\x13V ... (showing first 30 characters only)'
      download_code: 200
      start_time: 2017-09-08T05:00:00.495000
      arrival_time: 2017-09-08T05:02:05.252870
      end_time: 2017-09-08T05:04:12.245000
      sample_rate: 20.0
      maxgap_numsamples: 0.0
      download_id: 2
      request_start: 2017-09-08T05:00:05
      request_end: 2017-09-08T05:04:05
      queryauth: False
     relationships (1 of 6 loaded):
      event
      channel
      station: `Station` object
      classes
      datacenter
      download
    
    Segment
     columns (17 of 17 loaded):
      id: 2
      event_id: 1
      channel_id: 1
      datacenter_id: 1
      data_seed_id: GE.MTE..BHZ
      event_distance_deg: 77.53363626270473
      data: b'609801D MTE    BHZGE\x07\xe1\x00\xfb\x04:1\x00\x03\xb6 ... (showing first 30 characters only)'
      download_code: 200
      start_time: 2017-09-08T04:58:49.095000
      arrival_time: 2017-09-08T05:01:09.111579
      end_time: 2017-09-08T05:03:10.345000
      sample_rate: 20.0
      maxgap_numsamples: 0.0
      download_id: 2
      request_start: 2017-09-08T04:59:09
      request_end: 2017-09-08T05:03:09
      queryauth: False
     relationships (0 of 6 loaded):
      event
      channel
      station
      classes
      datacenter
      download
    
    Segment
     columns (17 of 17 loaded):
      id: 2
      event_id: 1
      channel_id: 1
      datacenter_id: 1
      data_seed_id: GE.MTE..BHZ
      event_distance_deg: 77.53363626270473
      data: b'609801D MTE    BHZGE\x07\xe1\x00\xfb\x04:1\x00\x03\xb6 ... (showing first 30 characters only)'
      download_code: 200
      start_time: 2017-09-08T04:58:49.095000
      arrival_time: 2017-09-08T05:01:09.111579
      end_time: 2017-09-08T05:03:10.345000
      sample_rate: 20.0
      maxgap_numsamples: 0.0
      download_id: 2
      request_start: 2017-09-08T04:59:09
      request_end: 2017-09-08T05:03:09
      queryauth: False
     relationships (1 of 6 loaded):
      event
      channel
      station: `Station` object
      classes
      datacenter
      download
    
</details>


```python
# Example 4: Accessing the segment's Obspy Objects
for segment in query:
    # 1) GET Obspy Stream Object (representing the waveform data)
    stream = segment.stream()
    print('Stream data (first 3 points):' + str(stream[0].data[:3]))
    # 2) TO REMOVE THE RESPONSE:
    # Get the segment inventory (this will access `segment.station`, see example above)
    inventory = segment.inventory()
    # remove the response IN PLACE:
    stream_remresp = stream.remove_response(inventory)

    # NOTE: segment.stream() NOW returns stream_remresp (response removed)
    # This is not due to Stream2segment but to a specific design choice of Obspy developers.
    # Check this:
    stream = segment.stream()
    print('Stream data PERMANENTLY MODIFIED (first 3 points):' + str(stream[0].data[:3]))
    # If you want to preserve segment.stream() use `copy()`:
    stream_remresp = stream.copy().remove_response(inventory)
    print('Stream data NOT MODIFIED (first 3 points):' + str(stream[0].data[:3]))
    # just show the first segment (no need to print stuff twice):
    break
session.close()
```

<details>
<summary>See output</summary>

    Stream data (first 3 points):[196 211  94]
    Stream data PERMANENTLY MODIFIED (first 3 points):[5.82973528e-07 5.26137453e-07 5.78937133e-07]
    Stream data NOT MODIFIED (first 3 points):[5.82973528e-07 5.26137453e-07 5.78937133e-07]

</details>

## Segment attributes list

Regardless of whether you are using the program from the terminal or from within a Notebook, each segment has a list of attributes which does not only make segment data and metadata very easily accessible in the user's code, but also makes the selection of suitable segments incredibly unique, powerful and easy to use. In a Notebook, the selection of segments can be provided with simple dict (see 'segment_select' above) of this form:
```
segment_select = {
  "<att>": "<expression>"
  "<att>": "<expression>"
  ...
}
```
where each <att> is a segment attribute and <expression> is a simplified SQL-select string
expression. Example:

1. To select and work on segments with downloaded data (at least one byte of data):
```
segment_select = {
  "has_data": "true"
}
```
2. To select and work on segments of stations activated in 2017 only:
```
segment_select = {
  "station.start_time": "[2017-01-01, 2018-01-01T00:00:00)"
}
```
(brackets denote intervals. Square brackets include end-points, round brackets exclude endpoints)

3. To select segments from specified ids, e.g. 1, 4, 342, 67 (e.g., ids which raised errors during
a previous run and whose id where logged might need inspection in the GUI):
```
segment_select = {
  "id": "1 4 342 67"
}
```
4. To select segments whose event magnitude is greater than 4.2:
```
segment_select = {
  "event.magnitude": ">4.2"
}
```
(the same way work the operators: =, >=, <=, <, !=)

5. To select segments with a particular channel sensor description:
```
segment_select = {
  "channel.sensor_description": "'GURALP CMG-40T-30S'"
}
```
(note: for attributes with str values and spaces, we need to quote twice, as otherwise
"GURALP CMG-40T-30S" would match 'GURALP' and 'CMG-40T-30S', but not the whole string.
See attribute types below)

The list of segment attribute names and types is:

```console
===================================== ==============================================================
Segment attribute                     Python type and (optional) description
===================================== ==============================================================
segment.id                            int: segment (unique) db id
segment.event_distance_deg            float: distance between the segment's station and
                                      the event, in degrees
segment.event_distance_km             float: distance between the segment's station and
                                      the event, in km, assuming a perfectly spherical earth
                                      with a radius of 6371 km
segment.start_time                    datetime.datetime: the waveform data start time
segment.arrival_time                  datetime.datetime: the station's arrival time of the waveform.
                                      Value between 'start_time' and 'end_time'
segment.end_time                      datetime.datetime: the waveform data end time
segment.request_start                 datetime.datetime: the requested start time of the data
segment.request_end                   datetime.datetime: the requested end time of the data
segment.duration_sec                  float: the waveform data duration, in seconds
segment.missing_data_sec              float: the number of seconds of missing data, with respect
                                      to the requested time window. It might also be negative
                                      (more data received than requested). This parameter is useful
                                      when selecting segments: e.g., if we requested 5
                                      minutes of data and we want to process segments with at
                                      least 4 minutes of downloaded data, then:
                                      missing_data_sec: '< 60'
segment.missing_data_ratio            float: the portion of missing data, with respect
                                      to the request time window. It might also be negative
                                      (more data received than requested). This parameter is useful
                                      when selecting segments: e.g., if you want to process
                                      segments whose real time window is at least 90% of the
                                      requested one, then: missing_data_ratio: '< 0.1'
segment.sample_rate                   float: the waveform data sample rate.
                                      It might differ from the segment channel's sample_rate
segment.has_data                      boolean: tells if the segment has data saved (at least
                                      one byte of data). This parameter is useful when selecting
                                      segments (in most cases, almost necessary), e.g.:
                                      has_data: 'true'
segment.download_code                 int: the code reporting the segment download status. This
                                      parameter is useful to further refine the segment selection
                                      skipping beforehand segments with malformed data (code -2):
                                      has_data: 'true'
                                      download_code: '!=-2'
                                      (We omit all other codes because of no interest. For details,
                                      see Table 2 in https://doi.org/10.1785/0220180314#tb2)
segment.maxgap_numsamples             float: the maximum gap or overlap found in the waveform data,
                                      in number of points. If 0, the segment has no gaps/overlaps.
                                      Otherwise, if >=1: the segment has gaps, if <=-1: the segment
                                      has overlaps. Values in (-1, 1) are difficult to interpret: a
                                      rule of thumb is to consider half a point (> 0.5 or <-0.5)
                                      a gap / overlap.
                                      This parameter is useful when selecting segments: e.g.,
                                      to select segments with no gaps/overlaps, then:
                                      maxgap_numsamples: '(-0.5, 0.5)'
segment.seed_id                       str: the seed identifier in the typical format
                                      [Network.Station.Location.Channel]. For segments
                                      with waveform data, `data_seed_id` (see below) might be
                                      faster to fetch.
segment.data_seed_id                  str: same as 'segment.seed_id', but faster because it
                                      reads the value stored in the waveform data. The drawback
                                      is that this value is null for segments with no waveform data
segment.has_class                     boolean: tells if the segment has (at least one) class
                                      assigned
segment.data                          bytes: the waveform (raw) bytes data. Used by `segment.stream()`
------------------------------------- ------------------------------------------------
segment.event                         object (attributes below)
segment.event.id                      int
segment.event.event_id                str: the id returned by the web service or catalog
segment.event.time                    datetime.datetime
segment.event.latitude                float
segment.event.longitude               float
segment.event.depth_km                float
segment.event.author                  str
segment.event.catalog                 str
segment.event.contributor             str
segment.event.contributor_id          str
segment.event.mag_type                str
segment.event.magnitude               float
segment.event.mag_author              str
segment.event.event_location_name     str
------------------------------------- ------------------------------------------------
segment.channel                       object (attributes below)
segment.channel.id                    int
segment.channel.location              str
segment.channel.channel               str
segment.channel.depth                 float
segment.channel.azimuth               float
segment.channel.dip                   float
segment.channel.sensor_description    str
segment.channel.scale                 float
segment.channel.scale_freq            float
segment.channel.scale_units           str
segment.channel.sample_rate           float
segment.channel.band_code             str: the first letter of channel.channel
segment.channel.instrument_code       str: the second letter of channel.channel
segment.channel.orientation_code      str: the third letter of channel.channel
segment.channel.station               object: same as segment.station (see below)
------------------------------------- ------------------------------------------------
segment.station                       object (attributes below)
segment.station.id                    int
segment.station.network               str: the station's network code, e.g. 'AZ'
segment.station.station               str: the station code, e.g. 'NHZR'
segment.station.netsta_code           str: the network + station code, concatenated with
                                      the dot, e.g.: 'AZ.NHZR'
segment.station.latitude              float
segment.station.longitude             float
segment.station.elevation             float
segment.station.site_name             str
segment.station.start_time            datetime.datetime
segment.station.end_time              datetime.datetime
segment.station.has_inventory         boolean: tells if the segment's station inventory has
                                      data saved (at least one byte of data).
                                      This parameter is useful when selecting segments: e.g.,
                                      to select only segments with inventory downloaded:
                                      has_inventory: 'true'
segment.station.datacenter            object (same as segment.datacenter, see below)
------------------------------------- ------------------------------------------------
segment.datacenter                    object (attributes below)
segment.datacenter.id                 int
segment.datacenter.station_url        str
segment.datacenter.dataselect_url     str
segment.datacenter.organization_name  str
------------------------------------- ------------------------------------------------
segment.download                      object (attributes below): the download execution
segment.download.id                   int
segment.download.run_time             datetime.datetime
------------------------------------- ------------------------------------------------
segment.classes.id                    int: the id(s) of the classes assigned to the segment
segment.classes.label                 int: the label(s) of the classes assigned to the segment
segment.classes.description           int: the description(s) of the classes assigned to the
                                      segment
===================================== ================================================
```