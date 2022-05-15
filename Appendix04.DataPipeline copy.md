# Data pipeline management

Data pipelines serves the purposes of data enrichment, transformation, analysis and input/output very well. Typical data pipeline solution such as `Spring Cloud Data Flow` and `Flink` leverage underlying database and message queues for data storage and communciation. For monolithic architecture, we may rely on `Guava EventBus` and implement simple pipeline APIs. 

```bash
┌───────────────────────┬──────────────┬────────────┐
│                       │              │            │
│                       │              │  Dashboard │
│      Web UI           │   Shell      │  Grafana   │
│                       │              │            │
├───────────────────────┼──────────────┼───┬────────┤
│    Dataflow Srv       │     Skipper  │   │        │
│                       │              ├───►        │
├───────────────────────┴──────────────┤   │        │
│ SCDF   A stream                      │   │time se-│
│ ┌─────┐  ┌─────┐            ┌─────┐  │   │ries DB │
│ │ Src │  │Proc │   ...      │Sink │  │   │        │
│ │     │  │     │ ─────────  │     │  │   │        │
│ ├─────┤  ├─────┤            ├─────┤  ├───►InfluxDB│
└─┴────┼┴──┴──▲─┼┴────────────┴─▲───┴──┘   │Promet..│
       │      │ │               │   Metrics│Wavefro.│
┌───┐ ┌▼──────┴─▼───────────────┴───┐      │        │
│DB │ │ Message Queue (rabbit/kafka)│      │        │
└───┘ └─────────────────────────────┘      └────────┘
```

## Message queue

Refer to [Appendix0](Appendix0.LocalDevSetup.md#kafka) for more details.

```bash
$ bin/kafka-topics.sh --describe --topic quickstart-events --bootstrap-server 192.168.1.100:9092
```

## Database setup

Refer to [Appendix0](Appendix0.LocalDevSetup.md#postgres) for more details.

```bash
$ psql -h 192.168.1.100 -U postgres
postgres=# CREATE DATABASE dataflow;
```