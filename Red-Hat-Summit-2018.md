# Red Hat Summit 2018

## OpenShift Cluster Details

Connection URL

https://console.summit.radanalyticslabs.io:8443

## Kafka Broker Details

Broker URL

`summit-kafka.kafka.svc:9092`

## Analyzer Details

Git Repository URL

`https://github.com/radanalyticsio/streaming-lab`

CONTEXT_DIR

`update-analyzer`

APP_ARGS

`--brokers=summit-kafka.kafka.svc:9092 --topic=social-firehose --visualizer-host=visualizer`

SPARK_OPTIONS

`--packages org.apache.spark:spark-streaming-kafka-0-8_2.11:2.1.0`

## Visualizer Details

Application Name

`visualizer`

Git Repository URL

`https://github.com/radanalyticsio/streaming-lab`

CONTEXT_DIR

`update-visualizer`
