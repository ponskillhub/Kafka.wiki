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

