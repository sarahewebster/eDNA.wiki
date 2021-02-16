This page is kept here for reference but the script described below is deprecated. There is a new cross-platform program available for exporting the deployment data to CSV files. Visit the link below for details.

https://bitbucket.org/uwaploe/ednacsv/src/master/


## Deprecated export script

The software repository contains a shell script which can used used to unpack the ndJSON data file into a set of CSV files. The script requires the Bash shell and the [jq](https://stedolan.github.io/jq/) program.

### Usage

The script takes a single command line argument, either a sampler data archive or ndJSON data file. If given an archive, it will unpack the archive and then create the CSV files in the archive directory. If given an ndJSON file, it will create the CSV files in the current directory.

#### Archive Example

``` shellsession
$ ednacsv.sh edna_20210120T023533.tar.gz
jq is /usr/local/bin/jq
Unpacking archive edna_20210120T023533.tar.gz
x edna_20210120T023533/
x edna_20210120T023533/deploy.cfg
x edna_20210120T023533/edna_20210120T023533.log
x edna_20210120T023533/edna_20210120T023533.ndjson
CSV files will be stored in edna_20210120T023533/
Creating sample_20210120T023533.csv ... done
Creating result_20210120T023533.csv ... done
Creating battery_20210120T023533.csv ... done
Creating depth_20210120T023533.csv ... done
```

#### ndJSON example

``` shellsession
$ ednacsv.sh edna_20210120T023533.ndjson
jq is /usr/local/bin/jq
Creating sample_20210120T023533.csv ... done
Creating result_20210120T023533.csv ... done
Creating battery_20210120T023533.csv ... done
Creating depth_20210120T023533.csv ... done
```
