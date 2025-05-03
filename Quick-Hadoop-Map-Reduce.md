# Hadoop MapReduce with Python (Streaming)

✅ **Prerequisite:** Hadoop 3.2.1 installed at `/home/hadoop/hadoop`

Start Hadoop:
```bash
start-all.sh
jps  # Confirm 5 daemons running
```

## 🔧 Disable IPv6 (if needed)
Guide: https://itsfoss.com/disable-ipv6-ubuntu-linux/

---

## 🐍 Install Python 3

Recommended: Python 3.8.5

Guides:
- https://phoenixnap.com/kb/how-to-install-python-3-ubuntu
- https://linuxize.com/post/how-to-install-python-3-8-on-ubuntu-18-04/

---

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

Make both files executable:
```bash
chmod +x mapper.py reducer.py
```

---

## 📘 Test Data File

Download:
```bash
wget https://www.gutenberg.org/files/27045/27045.txt
```

Upload to HDFS:
```bash
hadoop dfs -put 27045.txt /
hadoop dfs -ls /
```

---

## ⚙️ Test Locally
```bash
echo "foo foo quux labs foo bar quux" | ./mapper.py
cat 27045.txt | ./mapper.py
```

---

## 🧪 Hadoop Streaming Test

### Check or Add These to `mapred-site.xml`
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

Then run:
```bash
hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-3.2.1.jar \
  -file ./mapper.py -mapper ./mapper.py \
  -file ./reducer.py -reducer ./reducer.py \
  -input /27045.txt -output /gutenberg
```

To rerun:
```bash
hadoop dfs -rm -r -f /gutenberg
```

---

## 🔍 Monitor Job

Open in browser:
```
http://<your-vm-ip>:8088/
```

---