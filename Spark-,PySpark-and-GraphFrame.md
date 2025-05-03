# Apache Spark Installation

## 📦 Step-by-Step Installation

1. Download Spark:
```bash
wget https://archive.apache.org/dist/spark/spark-3.1.1/spark-3.1.1-bin-hadoop3.2.tgz
```

2. Extract the archive:
```bash
tar xvf spark-3.1.1-bin-hadoop3.2.tgz
```

3. Rename the folder:
```bash
mv spark-3.1.1-bin-hadoop3.2 spark
```

4. Add environment variables (optional):
```bash
nano ~/.bashrc
```

Add the following lines:
```bash
export SPARK_HOME=/home/hadoop/spark
export PATH=$PATH:$SPARK_HOME/bin
```

Apply changes:
```bash
source ~/.bashrc
```

5. Start Spark shell:
```bash
cd ~/spark
./bin/spark-shell
```

Use 4 cores:
```bash
./bin/spark-shell --master local[4]
```

# Spark MySQL JDBC Installation

## 📥 Download MySQL JDBC Driver

```bash
wget https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/8.0.31/mysql-connector-j-8.0.31.jar -O mysql.jar
```

## 📦 Move JDBC Jar to Spark's Jars Directory

```bash
mv mysql.jar /home/hadoop/spark/jars/
```

## 🛠️ (Optional) Add to CLASSPATH

Edit your `.bashrc`:
```bash
nano ~/.bashrc
```

Add:
```bash
export CLASSPATH=$CLASSPATH:/home/hadoop/spark/jars
```

Apply changes:
```bash
source ~/.bashrc
```

## 🚀 Launch PySpark with MySQL Connector

```bash
cd /home/hadoop/spark
./bin/pyspark --jars jars/mysql.jar
```

# GraphFrames Installation for PySpark (Spark 3.1.1)

## 1. 📥 Download GraphFrames Jar

```bash
wget https://repos.spark-packages.org/graphframes/graphframes/0.8.2-spark3.1-s_2.12/graphframes-0.8.2-spark3.1-s_2.12.jar
```

## 2. 📦 Move Jar to Spark

```bash
mv graphframes-0.8.2-spark3.1-s_2.12.jar /home/hadoop/spark/jars
```

## 3. 📚 Download Additional Ivy Dependencies

```bash
wget https://github.com/cchantra/bigdata.github.io/raw/refs/heads/master/spark/jars.tar.gz
tar xvf jars.tar.gz
mkdir -p ~/.ivy2/jars
mv jars ~/.ivy2/jars
```

## 4. ⚙️ Configure Environment

If `spark-env.sh` does not exist, create it:
```bash
cp /home/hadoop/spark/conf/spark-env.sh.template /home/hadoop/spark/conf/spark-env.sh
```

Edit it:
```bash
nano /home/hadoop/spark/conf/spark-env.sh
```

Add the following lines:
```bash
export PYTHONPATH=$PYTHONPATH:/home/hadoop/.ivy2/jars:/home/hadoop/spark/jars:.
export PATH=$PATH:/home/hadoop/.local/bin
export SPARK_HOME=/home/hadoop/spark
export PYTHONPATH=$SPARK_HOME/python:$SPARK_HOME/python/lib/py4j-0.10.8.1-src.zip:$PYTHONPATH
```

## 5. 🚀 Launch PySpark with GraphFrames

```bash
pyspark --jars /home/hadoop/spark/jars/graphframes-0.8.2-spark3.1-s_2.12.jar
```

Or using the package (if repo works):
```bash
pyspark --packages graphframes:graphframes:0.8.2-spark3.1-s_2.12
```

---

## Optional: Use in Jupyter Notebook

To launch:
```bash
PYSPARK_DRIVER_PYTHON=jupyter PYSPARK_DRIVER_PYTHON_OPTS="notebook --no-browser" \
pyspark --py-files graphframes-0.8.2-spark3.1-s_2.12.jar \
--jars graphframes-0.8.2-spark3.1-s_2.12.jar
```

Download notebook:
```bash
wget https://raw.githubusercontent.com/cchantra/bigdata.github.io/refs/heads/master/spark/graphframe.ipynb
```
