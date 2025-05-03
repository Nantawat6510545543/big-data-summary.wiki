# Apache Spark Installation

1. Download and extract Spark:
```bash
wget https://archive.apache.org/dist/spark/spark-3.1.1/spark-3.1.1-bin-hadoop3.2.tgz
tar xvf spark-3.1.1-bin-hadoop3.2.tgz
mv spark-3.1.1-bin-hadoop3.2 spark
```

2. Add environment variables:
```bash
nano ~/.bashrc
```
Add:
```bash
export SPARK_HOME=/home/hadoop/spark
export PATH=$PATH:$SPARK_HOME/bin
```
Apply:
```bash
source ~/.bashrc
```

3. Start Spark:
```bash
cd ~/spark
./bin/spark-shell
./bin/spark-shell --master local[4]
```

# Spark MySQL JDBC Installation

1. Download and move JDBC driver:
```bash
wget https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/8.0.31/mysql-connector-j-8.0.31.jar -O mysql.jar
mv mysql.jar /home/hadoop/spark/jars/
```

2. (Optional) Add to `.bashrc`:
```bash
nano ~/.bashrc
```
Add:
```bash
export CLASSPATH=$CLASSPATH:/home/hadoop/spark/jars
```
Apply:
```bash
source ~/.bashrc
```

3. Launch PySpark with MySQL connector:
```bash
cd /home/hadoop/spark
./bin/pyspark --jars jars/mysql.jar
```

# GraphFrames Installation (Spark 3.1.1)

1. Download and move GraphFrames jar:
```bash
wget https://repos.spark-packages.org/graphframes/graphframes/0.8.2-spark3.1-s_2.12/graphframes-0.8.2-spark3.1-s_2.12.jar
mv graphframes-0.8.2-spark3.1-s_2.12.jar /home/hadoop/spark/jars
```

2. Download and extract Ivy dependencies:
```bash
wget https://github.com/cchantra/bigdata.github.io/raw/refs/heads/master/spark/jars.tar.gz
tar xvf jars.tar.gz
mkdir -p ~/.ivy2/jars
mv jars ~/.ivy2/jars
```

3. Create/edit `spark-env.sh`:
```bash
cp /home/hadoop/spark/conf/spark-env.sh.template /home/hadoop/spark/conf/spark-env.sh
nano /home/hadoop/spark/conf/spark-env.sh
```

Add:
```bash
export PYTHONPATH=$PYTHONPATH:/home/hadoop/.ivy2/jars:/home/hadoop/spark/jars:.
export PATH=$PATH:/home/hadoop/.local/bin
export SPARK_HOME=/home/hadoop/spark
export PYTHONPATH=$SPARK_HOME/python:$SPARK_HOME/python/lib/py4j-0.10.8.1-src.zip:$PYTHONPATH
```

4. Launch PySpark with GraphFrames:
```bash
pyspark --jars /home/hadoop/spark/jars/graphframes-0.8.2-spark3.1-s_2.12.jar
```

Or with package option:
```bash
pyspark --packages graphframes:graphframes:0.8.2-spark3.1-s_2.12
```

# (Optional) Use GraphFrames in Jupyter

```bash
PYSPARK_DRIVER_PYTHON=jupyter PYSPARK_DRIVER_PYTHON_OPTS="notebook --no-browser" \
pyspark --py-files graphframes-0.8.2-spark3.1-s_2.12.jar \
--jars graphframes-0.8.2-spark3.1-s_2.12.jar
```

Download demo notebook:
```bash
wget https://raw.githubusercontent.com/cchantra/bigdata.github.io/refs/heads/master/spark/graphframe.ipynb
```
