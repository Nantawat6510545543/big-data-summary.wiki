# Hadoop MapReduce with Python (Streaming)

## 📝 Create `mapper.py` and `reducer.py`

### reducer.py
```bash
nano ~/reducer.py
```

Paste:
```python
#!/usr/bin/env python3
"""reducer.py"""
from operator import itemgetter
import sys

current_word = None
current_count = 0

for line in sys.stdin:
    line = line.strip()
    word, count = line.split('\t', 1)
    try:
        count = int(count)
    except ValueError:
        continue

    if current_word == word:
        current_count += count
    else:
        if current_word:
            print('%s\t%s' % (current_word, current_count))
        current_word = word
        current_count = count

if current_word:
    print('%s\t%s' % (current_word, current_count))
```

---

### mapper.py
```bash
nano ~/mapper.py
```

Paste:
```python
#!/usr/bin/env python3
"""mapper.py"""
import sys

for line in sys.stdin:
    line = line.strip()
    words = line.split()
    for word in words:
        print('%s\t1' % word)
```

Make both scripts executable:
```bash
chmod +x mapper.py reducer.py
```

---

## 📘 Test Data

Download sample text:
```bash
wget https://www.gutenberg.org/files/27045/27045.txt
```

Put file into HDFS:
```bash
hadoop dfs -put 27045.txt /
hadoop dfs -ls /
```

---

## 🧪 Local Test
```bash
echo "foo foo quux labs foo bar quux" | ./mapper.py
cat 27045.txt | ./mapper.py
```

---

## 🧩 Hadoop Streaming Job

### Edit `mapred-site.xml` if needed
```bash
nano $HADOOP_HOME/etc/hadoop/mapred-site.xml
```

Add if missing:
```xml
<property>
 <name>yarn.app.mapreduce.am.env</name>
 <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
</property>
<property>
 <name>mapreduce.map.env</name>
 <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
</property>
<property>
 <name>mapreduce.reduce.env</name>
 <value>HADOOP_MAPRED_HOME=$HADOOP_HOME</value>
</property>
```

### Run the job
```bash
hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-3.2.1.jar \
  -file ./mapper.py -mapper ./mapper.py \
  -file ./reducer.py -reducer ./reducer.py \
  -input /27045.txt -output /gutenberg
```

To rerun, clear previous output:
```bash
hadoop dfs -rm -r -f /gutenberg
```

---

## 🔍 View Output
```bash
hadoop dfs -cat /gutenberg/part-00000
```

## 🔍 Notebook command
```bash
!source ~/.bashrc
!~/hadoop/bin/hadoop
!~/hadoop/bin/hadoop dfs -ls /
!~/hadoop/bin/hadoop dfs -rm -r -f /gutenberg
```

```
!~/hadoop/bin/hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-3.2.1.jar \
  -file ./mapper.py -mapper ./mapper.py \
  -file ./reducer.py -reducer ./reducer.py \
  -input /27045.txt -output /gutenberg
```
