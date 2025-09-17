# Install [Apache Spark](https://spark.apache.org/)

## 1. Install Java 17
```
$sudo apt update
$sudo apt install openjdk-17-jdk -y

$java -version
```

Config JAVA_HOME
* Find path of JAVA `$readlink -f $(which java)`
```
$vi ~/.bashrc
```
Add to file
```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

Reload config and test
```
$source ~/.bashrc

$echo $JAVA_HOME
$java -version
```

## 2. Install Apache Spark
```
$wget https://dlcdn.apache.org/spark/spark-4.0.1/spark-4.0.1-bin-hadoop3.tgz

$tar -xzf spark-4.0.1-bin-hadoop3.tgz
$mv spark-4.0.1-bin-hadoop3 ~/spark
```

Config SPARK_HOME in file `~/.bashrc`
```
export SPARK_HOME=~/spark
export PATH=$SPARK_HOME/bin:$PATH
```

Reload config and test
```
$source ~/.bashrc

$echo $SPARK_HOME
$which pyspark
```

