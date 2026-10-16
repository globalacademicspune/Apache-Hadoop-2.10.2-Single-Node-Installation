# Hadoop 2.10.2 Single Node Installation Guide

## Step 1: Update System

```bash
sudo apt update
sudo apt upgrade -y
```

---

## Step 2: Configure SSH

Generate SSH key:

```bash
ssh-keygen
```

Enable passwordless SSH login:

```bash
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 400 ~/.ssh/authorized_keys
```

---

## Step 3: Install Java

Install OpenJDK 8:

```bash
sudo apt-get install openjdk-8-jdk -y
```

Verify installation:

```bash
java -version
```

---

## Step 4: Download Hadoop 2.10.2

Move to the home directory:

```bash
cd ~
```

Download Hadoop:

```bash
wget https://archive.apache.org/dist/hadoop/core/hadoop-2.10.2/hadoop-2.10.2.tar.gz
```

Alternative mirror:

```bash
wget -c https://mirrors.sonic.net/apache/hadoop/common/hadoop-2.10.2/hadoop-2.10.2.tar.gz
```

---

## Step 5: Extract and Move Hadoop

Extract archive:

```bash
tar -xzvf hadoop-2.10.2.tar.gz
```

Move Hadoop:

```bash
sudo mv hadoop-2.10.2 /usr/local/hadoop
```

---

## Step 6: Configure Environment Variables

Open `.bashrc`:

```bash
vi ~/.bashrc
```

Add:

```bash
# Hadoop Environment Variables

export HADOOP_HOME=/usr/local/hadoop
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native

export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin:$JAVA_HOME/bin
```

Apply changes:

```bash
source ~/.bashrc
```

Verify Hadoop:

```bash
hadoop version
```

---

## Step 7: Configure Hadoop Files

Move to configuration directory:

```bash
cd /usr/local/hadoop/etc/hadoop
```

### 7.1 Configure hadoop-env.sh

```bash
sudo vi hadoop-env.sh
```

Add:

```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

---

### 7.2 Configure core-site.xml

```bash
sudo vi core-site.xml
```

```xml
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>

    <property>
        <name>hadoop.tmp.dir</name>
        <value>/usr/local/hadoop_data/tmp</value>
    </property>
</configuration>
```

---

### 7.3 Configure hdfs-site.xml

```bash
sudo vi hdfs-site.xml
```

```xml
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>

    <property>
        <name>dfs.namenode.name.dir</name>
        <value>file:/usr/local/hadoop_data/dfs/namenode</value>
    </property>

    <property>
        <name>dfs.datanode.data.dir</name>
        <value>file:/usr/local/hadoop_data/dfs/datanode</value>
    </property>
</configuration>
```

---

### 7.4 Configure mapred-site.xml

Create file:

```bash
cp mapred-site.xml.template mapred-site.xml
```

Edit:

```bash
sudo vi mapred-site.xml
```

Add:

```xml
<configuration>
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
</configuration>
```

---

### 7.5 Configure yarn-site.xml

```bash
sudo vi yarn-site.xml
```

Add:

```xml
<configuration>

    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>

    <property>
        <name>yarn.resourcemanager.hostname</name>
        <value>localhost</value>
    </property>

</configuration>
```

---

## Step 8: Create Hadoop Data Directories

```bash
sudo mkdir -p /usr/local/hadoop_data/dfs/namenode

sudo mkdir -p /usr/local/hadoop_data/dfs/datanode

sudo chown -R ubuntu:ubuntu /usr/local/hadoop_data
```

---

## Step 9: Format NameNode

```bash
hdfs namenode -format
```

---

## Step 10: Start Hadoop Services

Start HDFS:

```bash
start-dfs.sh
```

Start YARN:

```bash
start-yarn.sh
```

---

## Step 11: Verify Hadoop Services

```bash
jps
```

Expected services:

* NameNode
* DataNode
* SecondaryNameNode
* ResourceManager
* NodeManager

---

## Step 12: Fix ResourceManager Web UI (Optional)

Check hostname:

```bash
hostname -f
```

Edit YARN configuration:

```bash
sudo vi yarn-site.xml
```

Add or update:

```xml
<property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
</property>

<property>
    <name>yarn.nodemanager.env-whitelist</name>
    <value>JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PREPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME</value>
</property>

<property>
    <name>yarn.resourcemanager.hostname</name>
    <value>YOUR_HOSTNAME</value>
</property>

<property>
    <name>yarn.resourcemanager.webapp.address</name>
    <value>YOUR_HOSTNAME:8088</value>
</property>

<property>
    <name>yarn.resourcemanager.address</name>
    <value>YOUR_HOSTNAME:8032</value>
</property>

<property>
    <name>yarn.resourcemanager.scheduler.address</name>
    <value>YOUR_HOSTNAME:8030</value>
</property>

<property>
    <name>yarn.resourcemanager.resource-tracker.address</name>
    <value>YOUR_HOSTNAME</value>
</property>
```

Restart Hadoop:

```bash
stop-yarn.sh
stop-dfs.sh

start-dfs.sh
start-yarn.sh
```
