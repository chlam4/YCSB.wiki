# InfluxDB Binding

## Java Client

This binding relies on the [`influxdb-java`]( https://github.com/influxdb/influxdb-java) client.  Since the artifact of its latest version is not available on any maven repository (see [here](https://github.com/influxdb/influxdb-java/issues/37)), it is required to checkout the following fork of `influxdb-java` and build the client locally.  

    git clone https://github.com/chlam4/influxdb-java.git
    cd influxdb-java/
    git checkout feature-backpressure-handling
    mvn clean install -DskipTests=true

In this fork of `influxdb-java`, a functionality is added to handle back-pressure messages from InfluxDB server that indicates either the Write-Ahead-Log (WAL) is full or the request times out.

## InfluxDB Binding Properties
This is the list of properties supported by the InfluxDB binding client:
* `influxdb.url` The URL of the InfluxDB instance to be tested.  Default: http://localhost:8086.  Used in both loading and query tests.
* `influxdb.user` The user credential to access the InfluxDB instance.  Default: user.  Used in both loading and query tests.
* `influxdb.password` The password credential to access the InfluxDB instance.  Default: password.  Used in both loading and query tests.
* `influxdb.batchsize` The batch size when inserting data points.  Default: 1.  Used in loading tests only.
* `influxdb.batchinterval` The maximum time interval to wait before any data point to be inserted to the database in the case where the number of data points waiting to be inserted is less than the batch size.  Default: 1.  Used in loading tests only.