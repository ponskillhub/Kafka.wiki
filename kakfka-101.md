Welcome to the Kafka wiki!

[confluent kafka courses](https://developer.confluent.io/learn-kafka/)

# Introduction

Records are stored in topics.
Each topic is divided into partitions
6 is the default partition size
the record partitioin is decided by the record key

# Confluent CLI

```
curl -sL --http1.1 https://cnfl.io/cli | sh -s -- latest
```

```
export PATH="$PATH:/workspaces/Kafka/bin"
```
```
@ponskillhub ➜ /workspaces/Kafka/bin (main) $ confluent login --save
Enter your Confluent Cloud credentials:
Email: ponskillhub@gmail.com
Password: *********
Logged in as "ponskillhub@gmail.com" for organization "5c6fb0b9-f433-4a61-8384-25f283d20fa2" ("Neudesic").
Free credits: $425.00 USD remaining
You are currently using a free trial version of Confluent Cloud. Add a payment method with `confluent admin payment update` to avoid an interruption in service once your trial ends.
```

```
@ponskillhub ➜ /workspaces/Kafka/bin (main) $ confluent environment list
  Current |     ID     |  Name    
----------+------------+----------
  *       | env-2rnkz1 | default  
```

```
@ponskillhub ➜ /workspaces/Kafka/bin (main) $ confluent environment use env-2rnkz1
Using environment "env-2rnkz1".
```

```
@ponskillhub ➜ /workspaces/Kafka/bin (main) $ confluent kafka cluster list
  Current |     ID     |     Name     | Type  | Provider | Region | Availability | Status  
----------+------------+--------------+-------+----------+--------+--------------+---------
          | lkc-q8896p | demo cluster | BASIC | azure    | eastus | single-zone  | UP      
```

```
@ponskillhub ➜ /workspaces/Kafka/bin (main) $ confluent api-key create --resource lkc-q8896p
It may take a couple of minutes for the API key to be ready.
Save the API key and secret. The secret is not retrievable later.
+------------+------------------------------------------------------------------+
| API Key    | M5JMZF2BDZ4VPU5F                                                 |
| API Secret | O70Av+pbTHe7vGP207/nAmYZS5L5Rx+D3qAn0TS3IWkezWyA/Id25Viw/mlmzNwo |
+------------+------------------------------------------------------------------+
```

```
@ponskillhub ➜ /workspaces/Kafka/bin (main) $ confluent api-key use M5JMZF2BDZ4VPU5F --resource lkc-q8896p
Using API Key "M5JMZF2BDZ4VPU5F".
```

```
@ponskillhub ➜ /workspaces/Kafka/bin (main) $ confluent kafka cluster use lkc-q8896p
Set Kafka cluster "lkc-q8896p" as the active cluster for environment "env-2rnkz1".
@ponskillhub ➜ /workspaces/Kafka/bin (main) $ confluent kafka topic list
  Name   
---------
  poems  
```

```
@ponskillhub ➜ /workspaces/Kafka/bin (main) $ confluent kafka topic consume --from-beginning poems
Starting Kafka Consumer. Use Ctrl-C to exit.
"not all who wanter are lost"
"the old that is strong dose not wither"
"all that is goals dose not glitter"
```

# Topics

# Partitions

```
messages with the same key will land on the same partition
```

```
@ponskillhub ➜ /workspaces/Kafka (main) $ confluent kafka topic describe poems
                   Name                   |        Value        | Read-Only  
------------------------------------------+---------------------+------------
  cleanup.policy                          | delete              | false      
  compression.type                        | producer            | true       
  delete.retention.ms                     |            86400000 | false      
  file.delete.delay.ms                    |               60000 | true       
  flush.messages                          | 9223372036854775807 | true       
  flush.ms                                | 9223372036854775807 | true       
  follower.replication.throttled.replicas |                     | true       
  index.interval.bytes                    |                4096 | true       
  leader.replication.throttled.replicas   |                     | true       
  max.compaction.lag.ms                   | 9223372036854775807 | false      
  max.message.bytes                       |             2097164 | false      
  message.downconversion.enable           | true                | true       
  message.format.version                  | 3.0-IV1             | true       
  message.timestamp.difference.max.ms     | 9223372036854775807 | false      
  message.timestamp.type                  | CreateTime          | false      
  min.cleanable.dirty.ratio               |                 0.5 | true       
  min.compaction.lag.ms                   |                   0 | false      
  min.insync.replicas                     |                   2 | false      
  num.partitions                          |                   6 | false      
  preallocate                             | false               | true       
  retention.bytes                         |                  -1 | false      
  retention.ms                            |           604800000 | false      
  segment.bytes                           |           104857600 | false      
  segment.index.bytes                     |            10485760 | true       
  segment.jitter.ms                       |                   0 | true       
  segment.ms                              |           604800000 | false      
  unclean.leader.election.enable          | false               | true     
```

```
@ponskillhub ➜ /workspaces/Kafka (main) $ confluent kafka topic create --partitions 1 poems_1
Created topic "poems_1".
```

```
@ponskillhub ➜ /workspaces/Kafka (main) $ confluent kafka topic produce poems_1 --parse-key
Starting Kafka Producer. Use Ctrl-C or Ctrl-D to exit.
1:"test1"
2:"test2"
3:"test3"
4:"test4"
5:"test5"
6:"test6"
```
# Brokers

# Replication

```
copies of data for fault tolerant
one lead partition and N-1 followers
```

# Producers

```
Its the producer which takes the decision on which partition to sent the records to
```

# Consumers

```
A single instance of a consumer will read records from all the partitions
Each record from a partition will be read in order
But there is no guaranty of ordering between messages in different partitions
when more consumers are added automatic rebalanding of the load happens
```

```
@ponskillhub ➜ /workspaces/Kafka (main) $ virtualenv env
created virtual environment CPython3.10.8.final.0-64 in 1649ms
  creator CPython3Posix(dest=/workspaces/Kafka/env, clear=False, no_vcs_ignore=False, global=False)
  seeder FromAppData(download=False, pip=bundle, setuptools=bundle, wheel=bundle, via=copy, app_data_dir=/home/codespace/.local/share/virtualenv)
    added seed packages: pip==23.1.2, setuptools==67.7.2, wheel==0.40.0
  activators BashActivator,CShellActivator,FishActivator,NushellActivator,PowerShellActivator,PythonActivator
@ponskillhub ➜ /workspaces/Kafka (main) $ ls
README.md  bin  env
@ponskillhub ➜ /workspaces/Kafka (main) $ source env/bin/activate
(env) @ponskillhub ➜ /workspaces/Kafka (main) $ pip install confluent-kafka
Collecting confluent-kafka
  Downloading confluent_kafka-2.1.1-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (3.9 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 3.9/3.9 MB 43.7 MB/s eta 0:00:00
Installing collected packages: confluent-kafka
Successfully installed confluent-kafka-2.1.1
(env) @ponskillhub ➜ /workspaces/Kafka (main) $ confluent kafka cluster describe
+----------------------+--------------------------------------------------------+
| Current              | true                                                   |
| ID                   | lkc-q8896p                                             |
| Name                 | demo cluster                                           |
| Type                 | BASIC                                                  |
| Ingress Limit (MB/s) |                                                    250 |
| Egress Limit (MB/s)  |                                                    750 |
| Storage              | 5 TB                                                   |
| Provider             | azure                                                  |
| Region               | eastus                                                 |
| Availability         | single-zone                                            |
| Status               | UP                                                     |
| Endpoint             | SASL_SSL://pkc-56d1g.eastus.azure.confluent.cloud:9092 |
| REST Endpoint        | https://pkc-56d1g.eastus.azure.confluent.cloud:443     |
| Topic Count          |                                                      3 |
+----------------------+--------------------------------------------------------+
```

```
(env) @ponskillhub ➜ /workspaces/Kafka (main) $ confluent api-key use M5JMZF2BDZ4VPU5F --resource lkc-q8896p
Using API Key "M5JMZF2BDZ4VPU5F".
```

# kafka connect

```
confluent kafka topic consume --from-beginning inventory
```

# schema registry

```
server process external to the broker
```