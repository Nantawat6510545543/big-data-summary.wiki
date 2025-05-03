# Apache Kafka Installation (v2.4.1)

## 1. Download and extract Kafka:
```bash
wget https://archive.apache.org/dist/kafka/2.4.1/kafka_2.11-2.4.1.tgz
tar xvf kafka_2.11-2.4.1.tgz
mv kafka_2.11-2.4.1 kafka
cd kafka
```

## 2. Configure Zookeeper:
```bash
nano config/zookeeper.properties
```
Update:
```
dataDir=./zookeeper
```

## 3. Start Zookeeper:
```bash
bin/zookeeper-server-start.sh config/zookeeper.properties
```

## 4. In a new terminal, start Kafka:
```bash
bin/kafka-server-start.sh config/server.properties
```

Note: Ensure your `CLASSPATH` does **not** contain conflicting Zookeeper jars (from Hive or Hadoop).
