# Overview

This document describes some common Kinesis Tee recipes.

This is for **version 0.2.0** of Kinesis Tee.

## Mirror Kinesis/Pass-Through stream

A common use for Kinesis Tee is mirroring a Kinesis stream to another AWS account, perhaps in another region.

In order to use Kinesis Tee as a pass-through (no filter/record changes) to another account, the following configuration can be used:

```{json}
{
  "schema": "iglu:com.snowplowanalytics.kinesistee.config/Configuration/avro/1-0-0",
  "data": {
    "name": "Mirror Kinesis stream",
    "targetStream": {
      "name": "my-target-stream",
      "targetAccount": {
        "com.snowplowanalytics.kinesistee.config.TargetAccount": {
          "awsAccessKey": "<<AWS_ACCESS_KEY>>",
          "awsSecretAccessKey": "<<AWS_SECRET_ACCESS_KEY>>",
          "region": "<<REGION>>"
        }
      }
    },
    "transformer": null,
    "filter": null
  }
}
```


## Converting Snowplow enriched events to nested JSON

Built in to Kinesis Tee is a “Snowplow enriched event to nested JSON” transformer.
This converts Snowplow enriched events (TSV) into (nested) JSON using the Snowplow Scala Analytics SDK.The following configuration can be used:

```{json}
{
  "schema": "iglu:com.snowplowanalytics.kinesistee.config/Configuration/avro/1-0-0",
  "data": {
    "name": "Snowplow enriched event to nested JSON",
    "targetStream": {
      "name": "my-target-stream",
      "targetAccount": {
        "com.snowplowanalytics.kinesistee.config.TargetAccount": {
          "awsAccessKey": "<<AWS_ACCESS_KEY>>",
          "awsSecretAccessKey": "<<AWS_SECRET_ACCESS_KEY>>",
          "region": "<<REGION>>"
        }
      }
    },
    "transformer":{
      "com.snowplowanalytics.kinesistee.config.Transformer":{
        "builtIn":"SNOWPLOW_ENRICHED_EVENT_TO_NESTED_JSON"
      }
    },
    "filter": null
  }
}
```

## Filtering records in real time

Consider Kinesis stream consisting of JSON monitoring events emitted by all the machines on a factory floor. The events look like this:

```{json}
{
  "machineId": "4fd3249e",
  "temp": 56.7,
  "lastTemp": 35.8
}
```

We want to pass on events indicating that a machine is overheating rapidly to a dedicated Kinesis stream:
```{json}
{
  "schema":"iglu:com.snowplowanalytics.kinesistee.config/Configuration/avro/1-0-0",
  "data":{
    "name":"My Kinesis Tee example",
    "targetStream": {
      "name": "my-target-stream",
      "targetAccount": {
        "com.snowplowanalytics.kinesistee.config.TargetAccount": {
          "awsAccessKey": "<<AWS_ACCESS_KEY>>",
          "awsSecretAccessKey": "<<AWS_SECRET_ACCESS_KEY>>",
          "region": "<<REGION>>"
        }
      }
    },
    "transformer": null,
    "filter":{
      "com.snowplowanalytics.kinesistee.config.Filter":{
        "javascript":"ZnVuY3Rpb24gZmlsdGVyKHJlY29yZCkgew0KICAgIHJldHVybiAocmVjb3JkLnRlbXAgLSByZWNvcmQubGFzdFRlbXAgPiAxMCk7DQp9"
      }
    }
  }
}
```
The javascript field in the above configuration contains a Base64 encoded JavaScript function. This function **must** be called *filter*, and in this case decodes to the following:
```{javascript}
function filter(record) {
  return (record.temp - record.lastTemp > 10);
}
```
This filter will only send a record from the Kinesis source stream into the sink stream if:

 * The record is parseable as JSON
 * The record contains numeric temp and lastTemp fields
 * The difference between temp and lastTemp is greater than 10 degrees
 * All other records will be silently discarded by Kinesis Tee.