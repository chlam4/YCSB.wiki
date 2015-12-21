This fork of YCSB aims to add support to benchmark performance of time-series databases.

A set of time-series workload has been defined, as well as corresponding binding interfaces that should be implemented by each time-series database to take advantage of those workload tests.

# Get Code
    git clone https://github.com/chlam4/YCSB.git
    cd YCSB/

This fork of YCSB adds the following three things on top of the [original YCSB](https://github.com/brianfrankcooper/YCSB):
* A workload defined for testing time series databases.
* The corresponding binding interfaces that should be implemented by a time series database client to conduct tests with above workload.
* A [binding](https://github.com/chlam4/YCSB/wiki/InfluxDB-Binding) for [InfluxDB](https://influxdb.com/).

# Run Tests

YCSB supports two kinds of tests - inserting data to the database, and running a set of operations against the database.  An operation can be a read, a write, an update or a range scan.  The profile of the set of operations as well as what data to insert and how they are inserted are defined and driven by something called "workload".  While the original YCSB has a set of [core workloads](https://github.com/brianfrankcooper/YCSB/wiki/Core-Workloads) for testing key-value stores, a new workload may be desired for special use cases in time series databases.

In this fork of YCSB a very basic [time-series workload](https://github.com/chlam4/YCSB/blob/feature-tsdb/core/src/main/java/com/yahoo/ycsb/workloads/TimeSeriesWorkload.java) is defined.  It restricts the loading test to only insert time series data points, and the operation test to only query data points of a metric over a time interval.  In the future, the operation test could be expanded to cover more complicated use cases such as querying multiple metrics in a single operation, temporal aggregation, and combinations among them.  There are a set of properties governing the time series data insertion and querying; see [here](#time-series-workload-properties) for the complete list.

## YCSB Script
Both loading and query tests are executed via the "bin/ycsb" script.  This assumes your time-series database already has the corresponding binding interfaces implemented.  To implement such interfaces for a new time-series database, please see [here](#time-series-database-binding-interfaces).

The usage of the ycsb script is as follows.  "bin/ycsb -h" will print out the available commands and databases, as well as a few options at the YCSB test client level that are applicable to all tests and all databases.

    usage: bin/ycsb command database [options]

## Loading Tests
A loading test for time-series databases is to insert data points into the database and measure how fast that can be done.  To execute a loading test, one would use the bin/ycsb script with the "load" command.  The following is an example that runs a loading test on InfluxDB using the predefined time series workload and with several optional properties:

    ./bin/ycsb load influxdb -P workloads/tsworkload -s -threads 2 -p tsdb.measurement.count=1000000 -p influxdb.batchsize=10000

Here is a description of each component in the above command.  For the complete list of YCSB properties, run `bin/ycsb -h`.  For the complete list of the time-series database workload properties, see [here](#time-series-workload-properties).  For the complete list of the InfluxDB properties, see [here](https://github.com/chlam4/YCSB/wiki/InfluxDB-Binding#influxdb-binding-properties).

* `./bin/ycsb`: The script to run.  To see all the arguments, try `./bin/ycsb -h`.
* `load`: The type of the test.  For time-series database tests, "load" means inserting data points.  The other type is "run" - which is to execute queries against the time-series databases.
* `influxdb`: The database to be tested.  This is actually a keyword that indicates which database client to be used. Please see the "DATABASES" section in the ycsb script.
* `-s`: Print the status to stderr.  This is a property at the top level in YCSB, applied to all tests and all databases.
* `-threads 2`: Use 2 client threads to execute the tests.  This is a property at the top level in YCSB, applied to all tests and all databases.
* `-p tsdb.measurement.count=1000000`: Insert for 1 million metrics (or time series or measurements in InfluxDB’s term)
This is a property at the time-series database level, applied to all tests driven by the time-series database workload.
* `-p influxdb.batchsize=10000`: Use a batch size of 10,000 to insert data points to InfluxDB.  This is a property only applied to InfluxDB.

## Query Tests
A query test for time-series databases, as currently supported, is to send queries of a single metric to the database and measure the operation rate and the latency of responses.  To execute a query test, one would use the `bin/ycsb` script with the "run" command.  The following is an example that runs a query test on InfluxDB using the predefined time series workload and with several optional properties:

    ./bin/ycsb run influxdb -P workloads/tsworkload -threads 2 -s -p tsdb.measurement.count=1000000 -p tsdb.query.length=3600 -p tsdb.timeUnit=SECONDS

Here is a description of each component in the above command.  For the complete list of YCSB properties, run "bin/ycsb -h".  For the complete list of the time-series database workload properties, see [here](#time-series-workload-properties).
* `./bin/ycsb`: The script to run.  To see all the arguments, try "./bin/ycsb -h".
* `run`: The type of the test.  For time-series database workload, "run" currently only means querying data points for a single metric, randomly selected among all available metrics for each query.  More sophisticated mix of operations can be developed later to be included in the TSDB workload.
* `influxdb`: The database to be tested.  This is actually a keyword that indicates which database client to be used. Please see the "DATABASES" section in the ycsb script.
* `-threads 2`: Use 2 client threads to execute the tests.  This is a property at the top level in YCSB, applied to all tests and all databases.
* `-p tsdb.measurement.count=1000000`: Queries are sent to 1 million metrics.  Each query is sent to a single metric, which is randomly picked among all available ones.  This is a property at the workload level, applied to all tests driven by the time-series database workload.
* `-p tsdb.query.length=3600`: Query for a time interval of 3600 time units.  This is a property at the workload level, applied to all query tests driven by the time-series database workload.
* `-p tsdb.timeUnit=SECONDS`: The time unit applied on the query parameters.  This is a property at the workload level, applied to all tests driven by the time-series database workload.

## Time-Series Workload Properties

All optional properties supported by the time series workload are organized in the following 5 categories:

### Tables, series (metrics, measurements) and fields

* `tsdb.table.prefix` The prefix string of the table into which data points are inserted.  This information is also used in query tests to form queries.  Default: “mydb”.  Used in both loading and query tests.
* `tsdb.table.count` The number of tables into which data points are inserted.  Data points of the same metric will always be inserted to the same table.  A query test will also use this information to send queries to all the tables uniformly randomly.  Default: 1.  Used in both loading and query tests.
* `tsdb.measurement.prefix` The prefix string of the measurement or metric or time series for which data points are generated in the test.  This information is also used in query tests to form queries.  Default: “measurement”.  Used in both loading and query tests.
* `tsdb.measurement.count` The number of measurements or metrics or time series to be inserted in the test.  A query test will also use this information to send queries to all measurements uniformly randomly.  Default: 1.  Used in both loading and query tests.
* `tsdb.field.prefix` The prefix string of the field for which data points are generated in the test.  This information is also used in query tests to form queries.  This seems only applicable to InfluxDB and may be moved to the InfluxDB level later.  Default: "field".  Used in both loading and query tests.
* `tsdb.field.count` The number of measurements or metrics or time series to be inserted in the test.  This seems only applicable to InfluxDB and may be moved to the InfluxDB level later.  Default: 1.  Used in both loading and query tests.

### Floating point value generator

* `tsdb.floatGenerator` Generator used to produce metric values in float to be inserted to the TSDB.  Supported generators include "Fixed" and "Uniform". With the "Fixed" generator, a single fixed value is generated for every metric value. With the "Uniform" generator, a float value is randomly generated uniformly over a specified interval for each metric value.  Default: Uniform.  Used in the loading test only.
* `tsdb.floatGenerator.fixed` The fixed value to be used in the "fixed" generator.  Default: 1.0.  Used in the loading test only.
* `tsdb.floatGenerator.lower` The lower bound of the interval used in the "Uniform" float generator.  Default: 0.0.  Used in the loading test only.
* `tsdb.floatGenerator.upper` The upper bound of the interval used in the "Uniform" float generator.  Default: 1.0.  Used in the loading test only.

### Time stamp generator in loading

* `tsdb.timestamp.generator` Generator used to generate timestamps for data points to be inserted.  There are two generators supported currently: "Realtime" and "Step". With "Realtime" generator, timestamps are generated based on the system time. A generated timestamp is reused for a specified number of datapoints, before it is refreshed to the latest system time.  With "Step" generator, timestamps are generated based on a configured start time, which can be anytime, and then incremented by a configured step size. A polling interval can also be specified, in conjunction with the total metric count, to control how many datapoints to be generated in each step of timestamps.  Default: Realtime.  Used in the loading test only.
* `tsdb.timestamp.start` Used with the "Step" timestamp generator, this is the start time stamp to be used during insertion of data points.  Default: Current system time.  Used in the loading only.
* `tsdb.timestamp.polling.interval` Used with the "Step" timestamp generator, this is the polling interval, or the duration of time between two consecutive data points of each metric.  Default: 4 minutes.  Used in the loading test only.
* `tsdb.timestamp.step` Used with the "Step" timestamp generator, this is the delta between the current time stamp and the next time stamp during insertion of data points.  There are generally data points of multiple metrics to be inserted using the same time stamp. This number is calculated by this "step" value, the total number of metrics, and the polling interval.  Default: 10 milliseconds.  Used in the loading test only.
* `tsdb.timestamp.perStepCount` Used with the "Realtime" timestamp generator, this is the number of datapoints to be generated per timestamp.  Default: The smaller of 1000 or the total metric count.  Used in the loading test only.
* `tsdb.timeUnit` The time unit used in the queries.  Valid time units are in the form of the string representation of a
java.util.concurrent.TimeUnit. They include: DAYS, HOURS, MICROSECONDS, MILLISECONDS, MINUTES, NANOSECONDS, SECONDS.
Default: MILLISECONDS.  Used in both loading and query tests.

### Query parameters

* `tsdb.query.length` The length of each query in terms of time.  Time unit is specified in "tsdb.timeUnit". The end time of a query is randomly chosen from an interval explained below. The start time of the query is calculated from the end time and the length of the query.  Default: One hour.  Used in query tests only.
* `tsdb.query.toTime.lb` The lower bound of the time interval from which the end time of the query interval is randomly chosen.  If the lower and the upper bounds are the same, then the query interval will always be the same interval for each query in the test.  Default: Current time.  Used in query tests only.
* `tsdb.query.toTime.ub` The upper bound of the time interval from which the end time of the query interval is randomly chosen.  Default: Current time.  Used in query tests only.
* `tsdb.query.toTime.refreshInterval` The interval after every of which the from/to times of the queries will be refreshed.  Refreshing the from/to times is to advance those times by the same interval. If the to time of the queries is the default current time, then it will be refreshed to the latest time at every such interval.  This refreshing mechanism is disabled by default or configured as non-positive.  Default: 0.  Used in query tests only.

### Query key distribution
* `tsdb.query.keyGenerator` The generator used to generate query keys (metric id's).  Currently supported query key generators include "Uniform", "Zipfian" and "ScrambledZipfian". With "Uniform" generator, keys are generated randomly and uniformly over 0 (inclusive) and max metric count (exclusive). With "Zipfian" or "ScrambledZipfian" generator, some keys will be generated more than the others. To understand more about Zipfian distribution is, please read its [Wikipedia page](https://en.wikipedia.org/wiki/Zipf%27s_law).  Default: Uniform.  Used in query tests only.
* `tsdb.query.keyGenerator.zipfianConstant` The constant that characterizes how much some keys will be generated more than the others. To understand more about it, please read the [Wikipedia page](https://en.wikipedia.org/wiki/Zipf%27s_law).  DefaultL 0.99.  Used in query tests only.

# Time-Series Database Binding Interfaces
To run tests defined by the time-series database workload, it is required that there exists a binding client that implements a set of interfaces for the target database.  Currently, the following two interfaces are defined and added to DB.java in my fork of YCSB.  To add support for a new time series database, one will need to implement such interfaces.  An example of such a binding (for InfluxDB) can be found [here](https://github.com/chlam4/YCSB/blob/master/influxdb/src/main/java/com/yahoo/ycsb/db/InfluxDBClient.java).

    /**
     * Insert the given time series data points to the database.
     * @param table The name of the table
     * @param key The name of the key (or measurement)
     * @param datapoints Data points to be inserted
     * @return The result of the operation.
     */
    public Status insertDatapoints(String table, String key, List<DataPointWithMetricID> datapoints) {
        return Status.NOT_IMPLEMENTED;
    }

    /**
     * Perform a query on the given metric (key/field) over a period of time.
     * @param table The name of the table
     * @param key The name of the key (or measurement)
     * @param field The name of the field (or metric)
     * @param startTime The starting time
     * @param endTime The ending time
     * @param timeUnit Time unit
     * @param result The query result
     * @return The result of the operation.
     */
    public Status scanDatapoints(String table, String key, String field,
            long startTime, long endTime,
            java.util.concurrent.TimeUnit timeUnit, Vector<DataPoint> result) {
        return Status.NOT_IMPLEMENTED;
    }
    // TODO: Define an interface for retrieving multiple metrics
    // TODO: Define an interface for temporal aggregation