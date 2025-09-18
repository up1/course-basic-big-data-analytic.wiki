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

## 3. Setting Up a Python Virtual Environment for Jupyter

Install Python
```
$sudo apt install python3.13-full -y
```

Create Virtual Environment
```
$python3 -m venv venv
$source venv/bin/activate
```

Install Jupyter Notebook
```
$pip install --upgrade pip
$pip install jupyter
```

Install PySpark
```
$pip install pyspark
$pip list
```

## 4. Start Cluster
Edit config
```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH

export SPARK_HOME=~/spark
export PATH=$SPARK_HOME/bin:$PATH
export PATH=$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin
export PYSPARK_PYTHON=/root/demo/venv/bin/python3

export PYSPARK_DRIVER_PYTHON=jupyter
export PYSPARK_DRIVER_PYTHON_OPTS="notebook"
```

Start master
```
$start-master.sh
```

Access to UI
* http://localhost:8080

Add workers
* check data in file `/etc/hosts`
```
$start-worker.sh spark://spark-server-01:7077
```

Start spark-shell
```
$spark-shell

Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 4.0.1
      /_/
         
Using Scala version 2.13.16 (OpenJDK 64-Bit Server VM, Java 17.0.16)
Type in expressions to have them evaluated.
Type :help for more information.
25/09/17 15:06:27 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Spark context Web UI available at http://10.15.0.5:4040
Spark context available as 'sc' (master = local[*], app id = local-1758121589638).
Spark session available as 'spark'.

scala>
```

## 5. Configuring PySpark to Launch Jupyter

Config Jupyter Integration in file `~/.bashrc`
```
export PYSPARK_DRIVER_PYTHON=jupyter
export PYSPARK_DRIVER_PYTHON_OPTS="notebook"
```

Reload config and test
```
$source ~/.bashrc
```

Start Jupyter Notebook
```
$jupyter notebook --generate-config
```

Edit file `~/.jupyter/jupyter_notebook_config.py`
```
$vi ~/.jupyter/jupyter_notebook_config.py
```
Edit
```
c.NotebookApp.ip = '0.0.0.0'
c.NotebookApp.open_browser = False
```

Start server
```
$nohup jupyter notebook --port 8888 --allow-root  &
```

Demo code in Jupyter notebook
```
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("TestSpark").getOrCreate()
df = spark.range(10).toDF("num")
df.show()
```

Result
```
+---+
|num|
+---+
|  0|
|  1|
|  2|
|  3|
|  4|
|  5|
|  6|
|  7|
|  8|
|  9|
+---+
```


## Reference websites
* https://dev.to/gervaisamoah/comprehensive-guide-to-running-apache-spark-4-with-jupyter-on-ubuntu-for-python-developers-19ph
* https://phoenixnap.com/kb/install-spark-on-ubuntu
* https://phoenixnap.com/kb/spark-streaming
* https://github.com/cerndb/SparkTraining
* https://www.kaggle.com/code/padmapriyatr/exploratory-data-analysis-on-netflix-data
