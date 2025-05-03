# Hadoop Setup (Pseudo-Distributed) on Ubuntu

## 1. Install Java
```bash
sudo apt update
sudo apt install openjdk-8-jdk
```

## 2. Create Hadoop User
```bash
sudo adduser hadoop
sudo usermod -aG sudo hadoop
sudo passwd hadoop
```

## 3. SSH Key Setup (as hadoop user)
Login as the `hadoop` user (replace with your actual IP if different):
```bash
ssh hadoop@10.3.132.222
```

Generate and configure key-based SSH:
```bash
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys
```

Test the connection to your VM (replace with your actual IP if different):
```bash
ssh hadoop@10.3.132.222
exit
```

## 4. Download and Extract Hadoop
```bash
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.2.1/hadoop-3.2.1.tar.gz
tar xzf hadoop-3.2.1.tar.gz
mv hadoop-3.2.1 hadoop
```

## 5. Set Environment Variables

Edit `.bashrc`:
```bash
nano ~/.bashrc
```

Add to the end:
```bash
export HADOOP_HOME=/home/hadoop/hadoop
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
```

Apply the changes:
```bash
source ~/.bashrc
```

## 6. Set JAVA_HOME in Hadoop

Edit `hadoop-env.sh`:
```bash
nano $HADOOP_HOME/etc/hadoop/hadoop-env.sh
```

Add:
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

## 7. Configure XML Files

### core-site.xml
```bash
nano $HADOOP_HOME/etc/hadoop/core-site.xml
```

Paste:
```xml
<configuration>
  <property>
    <name>fs.default.name</name>
    <value>hdfs://localhost:9000</value>
  </property>
</configuration>
```

### hdfs-site.xml
```bash
nano $HADOOP_HOME/etc/hadoop/hdfs-site.xml
```

Paste:
```xml
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
  <property>
    <name>dfs.name.dir</name>
    <value>file:///home/hadoop/hadoopdata/hdfs/namenode</value>
  </property>
  <property>
    <name>dfs.data.dir</name>
    <value>file:///home/hadoop/hadoopdata/hdfs/datanode</value>
  </property>
</configuration>
```

### mapred-site.xml
```bash
nano $HADOOP_HOME/etc/hadoop/mapred-site.xml
```

Paste:
```xml
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```

### yarn-site.xml
```bash
nano $HADOOP_HOME/etc/hadoop/yarn-site.xml
```

Paste:
```xml
<configuration>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
</configuration>
```

## 8. Format NameNode
```bash
hdfs namenode -format
```

## 9. Start Hadoop Services
```bash
cd $HADOOP_HOME/sbin/
./start-all.sh
jps
```

## 10. Access Web Interfaces
- NameNode: `http://<yourip>:9870`
- ResourceManager: `http://<yourip>:8088`

## 11. Optional: Open Ports or Use SSH Tunnel

To allow port through firewall:
```bash
sudo ufw allow 9870/tcp
sudo ufw reload
```

Use SSH tunnel if firewall blocks browser access:
```bash
ssh -L 9870:10.3.132.222:9870 hadoop@10.3.132.222
```

Then open:
```
http://localhost:9870
```
