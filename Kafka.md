
# Apache Kafka Installation (v2.4.1)

## 1. Download and Extract Kafka
```bash
wget https://archive.apache.org/dist/kafka/2.4.1/kafka_2.11-2.4.1.tgz
tar xvf kafka_2.11-2.4.1.tgz
mv kafka_2.11-2.4.1 kafka
cd kafka
```

## 2. Configure ZooKeeper
```bash
nano config/zookeeper.properties
```
Update:
```
dataDir=./zookeeper
```

Start ZooKeeper:
```bash
bin/zookeeper-server-start.sh config/zookeeper.properties
```

## 3. (Optional) Fix ZooKeeper Port Conflict

If ZooKeeper fails to start or is already running on port `2181`, update Kafka config:
```bash
nano config/server.properties
```

On line 123 change:
```
zookeeper.connect=localhost:2181
```
To:
```
zookeeper.connect=localhost:32181
```

Then adjust ZooKeeper config to match:
```bash
nano config/zookeeper.properties
```
Change:
```
clientPort=32181
```

## 4. Start Kafka Broker
```bash
bin/kafka-server-start.sh config/server.properties
```
