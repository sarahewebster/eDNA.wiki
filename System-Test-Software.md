
There are several programs available to test the various components of the sampler. All of these programs must be run from the shell prompt on the sampler CPU board.

## pumptest

This program tests the pumping system. The selected valve is opened, the pump is started, the flow meter is sampled, and status information is written to the console. Exit the program by typing *ctrl-c*.

The *--help* command line option displays a usage message:

``` shellsession
    pi@raspberrypi:~ $ pumptest --help
    usage: pumptest [-h] [--syscfg FILE] [--valve VALVE] [--rate HZ] NAME

    Test the eDNA pumping system

    positional arguments:
        NAME           pump to run; sample or ethanol

    optional arguments:
      -h, --help     show this help message and exit
      --syscfg FILE  location of the system confguration file
      --valve VALVE  valve to open; 1, 2, 3 or ethanol
      --rate HZ      flow meter sampling rate in Hz
```

The default value for *--valve* is 1 and the default value for *--rate* is 2.

### Example

``` shellsession
    pi@raspberrypi:~ $ pumptest --valve 3 --rate 4 sample
```

## prtest

This program reads the enviromental pressure sensor or the filter (differential) pressure sensor and writes the values to the console. Exit the program by typing *ctrl-c*.

``` shellsession
    pi@raspberrypi:~ $ prtest --help
    usage: prtest [-h] [--syscfg FILE] [--rate HZ] [--dbars] NAME

    Test an eDNA pressure sensor

    positional arguments:
      NAME           pressure sensor to test; env or filter

    optional arguments:
      -h, --help     show this help message and exit
      --syscfg FILE  location of the system confguration file
      --rate HZ      sensor sampling rate in Hz
      --dbars        return gauge pressure in decibars
```

The default value for *--rate* is 2.
