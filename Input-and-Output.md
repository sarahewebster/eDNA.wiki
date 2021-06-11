
The eDNA data collection program takes a deployment configuration file as input and creates a compressed TAR archive containing three files as output.

## Deployment Configuration

The configuration file uses a format similar to a Microsoft Windows INI file. A example is show below, the comments (lines starting with '#') explain each parameter (key = value pair).

``` ini

    [Deployment]
    # Allowed error in decibars when seeking the
    # sample depth
    SeekErr = 2
    # Allowed depth error in decibars when sampling, if
    # the sampler moves more than +/- DepthErr during
    # a sample, a flag will be set in the output data.
    DepthErr = 2
    # Pressure sampling rate when seeking
    PrRate = 4
    # Maximum time, in seconds, to seek to any sample depth
    # A value of 0 means "wait forever".
    SeekTime = 1800
    # If set to true/yes/on, samples will be collected on
    # the down-cast (shallowest sample first)
    Downcast = false

    # Metadata section is optional, the key/value pairs are
    # passed unchanged to the metadata record in the output
    # file.
    [Metadata]
    Cruise = 2021-06
    Cast = 001

    [Sample.1]
    # Sample depth in decibars. Sampling will start when the
    # instrument reaches Depth +/- DepthErr
    Depth=10

    [Sample.2]
    Depth=20

    [Sample.3]
    Depth=50

    # The sections below are in the system configuration, uncomment
    # and adjust if you wish to override the settings

    # Data collection settings. Fluid is pumped until either the
    # desired amount (in liters) is collected or the time (seconds)
    # expires.
    #[Collect.Sample]
    #Amount=0.2
    #Time=30
    #[Collect.Ethanol]
    #Amount=0.01
    #Time=20
```

There are four required sections; Deployment, Sample.1, Sample.2, and Sample.3, each sample will be associated with a color-coded filter. The section names are case sensitive but the keys within each section are not, i.e., DepthErr, deptherr, and DEPTHerr are all the same key. Note that the samples will be collected in depth order not sample order.

It is also possible to override the system configuration parameters in the deployment configuration file. The details of the system configuration will be covered in a separate document.

## Data Archive

A deployment produces a directory (folder) containing three files:

1. The deployment configuration file; *deploy.cfg*
2. The deployment log file; *edna_YYYYmmddTHHMMSS.log*
3. The deployment data file; *edna_YYYYmmddTHHMMSS.ndjson*

The timestamp incorporated into the log and data files is the deployment start time (UTC) and serves as the deployment ID.

### Configuration File

This contains the merged content of the input Deployment Configuration file and the System Configuration file.

### Log file

This file contains timestamped log entries from the data collection program. It's useful for diagnosing the cause of any problems that occur.

``` irc-log
2020-10-16 09:13:27.587 INFO GPIO mode set
2020-10-16 09:13:27.587 INFO Starting deployment: 20201016T161327
2020-10-16 09:13:27.587 INFO Event detector started on pin 20
2020-10-16 09:13:27.588 INFO Counter flowmeter reset
2020-10-16 09:13:27.588 INFO Seeking depth for sample 1; 24.00 +/- 5.00
2020-10-16 09:13:27.588 INFO Collecting sample 1
2020-10-16 09:13:27.588 INFO Starting sample 1
```

### Data file

The data file uses the [Newline Delimited JSON](http://ndjson.org) format containing four different types of records. All of the records have the same general structure.

``` json
{
    "t": <timestamp>,
    "event": <type of record>,
    "data": <data object or list>
}
```

The *timestamp* property is a string in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format with millisecond precision. The *event* property is a string that distinguishes between the record types.

The software repository contains a [Bash script](https://github.com/sarahewebster/eDNA/blob/master/pyedna/scripts/ednacsv.sh) that can be used to create a set of CSV files from the deployment data file, see the [script documentation](Data-Unpacking) for more information.

#### sample.N

These records are generated when a water sample is being collected, *N* is the sample index; 1-3.

``` json
{"t": "2020-10-14T18:09:47.248+00:00", "event": "sample.1", "data": {"elapsed": 0.0, "amount": 0.0, "pr": 10.344, "pr_ok": true, "depth": 23.797}}
{"t": "2020-10-14T18:09:47.352+00:00", "event": "sample.1", "data": {"elapsed": 0.105, "amount": 0.001, "pr": 11.966, "pr_ok": true, "depth": 23.338}}
```

The data object contains the following properties.

* **elapsed**: time in seconds since the sample started
* **amount**: amount of water pumped in liters
* **pr**: pressure across the filter in psi
* **pr_ok**: boolean value; `false` if *pr* exceeds its maximum value
* **depth**: sample depth in decibars

#### result.N

These records are generated after a water sample has been successfully collected and the ethanol has been added, *N* is the sample index; 1-3.

``` json
{"t": "2020-10-14T18:10:20.306+00:00", "event": "result.1", "data": {"elapsed": 33.005, "vwater": 0.102, "vethanol": 0.01, "overpressure": true, deptherror: false}}
```

The data object contains the following properties.

* **elapsed**: time in seconds since the sample started
* **vwater**: total volume of water pumped for this sample
* **vethanol**: total volume of ethanol pumped for this sample
* **overpressure**: boolean value; `true` if the pressure across the filter exceeded its maximum at any time during the sample.
* **deptherror**: boolean value; `true` if the depth range window was exceeded during the sample.

#### depth

These records are generated while the sampler is seeking the depth at which to collect the next sample.

``` json
{"t": "2020-10-14T18:10:20.307+00:00", "event": "depth", "data": {"depth": 24.437}}
```

The data object contains a single property, the depth in decibars.

#### battery-N

These records are generated at various times during the deployment, *N* is the battery number; 0 or 1

``` json
{"t": "2020-10-14T18:10:25.341+00:00", "event": "battery-0", "data": {"v": 15.015, "a": -1.234, "soc": 75}}
```

The data object contains the following properties.

* **v**: battery voltage in volts
* **a**: battery current draw in amps, negative value for discharge
* **soc**: state of charge as a percentage

#### metadata

These records contain the contents of the Metadata section from the configuration file. There will typically only be one metadata record at the start of the file. The *data* property is a list of strings; *key1*, *value1*, *key2*, *value2*, etc.

``` json
{"t": "2020-10-14T18:10:18.322+00:00", "event": "metadata", "data": ["Cruise", "2021-06", "Cast", "001"] }
```
