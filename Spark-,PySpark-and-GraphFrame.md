# Apache Spark Setup and Basics

## 📦 Install Spark

Download and extract Spark:

```bash
wget https://archive.apache.org/dist/spark/spark-3.1.1/spark-3.1.1-bin-hadoop3.2.tgz
tar xvf spark-3.1.1-bin-hadoop3.2.tgz
mv spark-3.1.1-bin-hadoop3.2 spark
```

Start Spark Shell:
```bash
cd spark
./bin/spark-shell
```

Use 4 cores:
```bash
./bin/spark-shell --master local[4]
```

---

## ⚙️ Spark RDD Basics

### Create an RDD
```scala
val data = 1 to 10000
val distData = sc.parallelize(data)
```

### RDD Transformations
```scala
distData.map(x => x * 2)
distData.filter(_ < 10)
```

### Actions
```scala
distData.count()
distData.reduce(_ + _)
```

### Cache and Reuse
```scala
val f = sc.textFile("README.md")
val w = f.flatMap(_.split(" ")).map(word => (word, 1)).cache()
w.reduceByKey(_ + _).collect()
```

---

## 📤 Shared Variables

### Broadcast Variable
```scala
val broadcastVar = sc.broadcast(Array(1, 2, 3))
```

### Accumulator
```scala
val accum = sc.longAccumulator("My Accumulator")
sc.parallelize(Array(1, 2, 3)).foreach(x => accum.add(x))
accum.value
```

---

## 🗃️ Load Data from HDFS
```bash
hadoop fs -mkdir /spark_data
hadoop fs -put yourfile.csv /spark_data
```

In Spark Shell:
```scala
val data = spark.read.textFile("hdfs://localhost:9000/spark_data/yourfile.csv")
data.show()
```

---

## 📊 Write Output to HDFS
```scala
data.write.json("hdfs://localhost:9000/spark_data/output/json")
data.write.parquet("hdfs://localhost:9000/spark_data/output/parquet")
```

---

## 🐍 PySpark Example

Create a file `SimpleApp.py`:
```python
from pyspark import SparkContext

sc = SparkContext("local", "Simple App")
logData = sc.textFile("hdfs://localhost:9000/RELEASE").cache()
print("Lines with a:", logData.filter(lambda s: 'a' in s).count())
print("Lines with b:", logData.filter(lambda s: 'b' in s).count())
```

Run it:
```bash
./bin/spark-submit --master local[4] SimpleApp.py
```

---

## ✅ Example Data (Optional)

```bash
wget https://raw.githubusercontent.com/mapr-demos/getting-started-spark-on-mapr/master/data/auctiondata.csv
hadoop fs -put auctiondata.csv /spark_data
```

In Spark:
```scala
val df = spark.read.format("csv").option("inferSchema", true).load("hdfs://localhost:9000/spark_data/auctiondata.csv")
df.toDF("auctionid", "bid", "bidtime", "bidder", "bidderrate", "openbid", "price", "item", "daystolive")
```

---

## 🔁 Stop Spark Shell

Use:
```scala
:quit
```
or
```bash
Ctrl + C
```
