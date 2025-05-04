# HBase Installation

## 1. Download and Extract HBase

```bash
wget http://archive.apache.org/dist/hbase/1.4.13/hbase-1.4.13-bin.tar.gz
tar xvf hbase-1.4.13-bin.tar.gz
mv hbase-1.4.13 hbase
```

## 2. Configure `hbase-env.sh`

```bash
nano /home/hadoop/hbase/conf/hbase-env.sh
```

Add or update:
```bash
export JAVA_HOME="$(jrunscript -e 'java.lang.System.out.println(java.lang.System.getProperty("java.home"));')"
export HBASE_HOME=/home/hadoop/hbase
export PATH=$PATH:/home/hadoop/hbase/bin
export CLASSPATH=$CLASSPATH:/home/hadoop/hbase/lib
export HBASE_MANAGES_ZK=true
```

Alternatively, add these lines to `~/.bashrc`.

## 3. Configure `hbase-site.xml` (Standalone Mode)

```bash
nano /home/hadoop/hbase/conf/hbase-site.xml
```

Paste:
```xml
<configuration>
  <property>
    <name>hbase.rootdir</name>
    <value>file:/home/hadoop/hbase/HFiles</value>
  </property>
  <property>
    <name>hbase.zookeeper.property.dataDir</name>
    <value>/home/hadoop/zookeeper</value>
  </property>
</configuration>
```

## 4. Start HBase

```bash
cd /home/hadoop/hbase/bin
./start-hbase.sh
```