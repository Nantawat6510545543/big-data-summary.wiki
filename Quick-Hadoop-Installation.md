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
```bash
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys
ssh hadoop@localhost
exit
```

## 4. Download and Extract Hadoop
```bash
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.2.1/hadoop-3.2.1.tar.gz
tar xzf hadoop-3.2.1.tar.gz
mv hadoop-3.2.1 hadoop
```

## 5. Set Environment Variables (`~/.bashrc`)
```bash
export HADOOP_HOME=/home/hadoop/hadoop
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
```
Then apply:
```bash
source ~/.bashrc
```

## 6. Set JAVA_HOME in Hadoop
Edit:
```bash
nano $HADOOP_HOME/etc/hadoop/hadoop-env.sh
```
Add:
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

## 7. Configure XML Files

### core-site.xml
```xml
<configuration>
  <property>
    <name>fs.default.name</name>
    <value>hdfs://localhost:9000</value>
  </property>
</configuration>
```

### hdfs-site.xml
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
```xml
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```

### yarn-site.xml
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

## 9. Start Hadoop
```bash
cd $HADOOP_HOME/sbin/
./start-all.sh
jps
```

## 10. Access Web UI
- NameNode: `http://<yourip>:9870`
- ResourceManager: `http://<yourip>:8088`

## 11. Open Ports or Use SSH Tunnel
If firewall is active:
```bash
sudo ufw allow 9870/tcp
sudo ufw reload
```

SSH tunnel (if needed):
```bash
ssh -L 9870:10.3.134.8:9870 hadoop@10.3.134.8
```
Then visit:
```
http://localhost:9870
```
