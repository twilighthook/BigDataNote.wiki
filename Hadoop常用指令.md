* 初始化namenode，並執行
```
hdfs namenode -format
{HADOOP_PATH}/sbin/start-all.sh
```

***

* 列出hdfs系統下面的文件
```
hadoop fs -ls /
```
* 列出hdfs所有文件
```
hadoop fs -ls -R /
```

***

* 在hdfs新建資料夾
```
hadoop fs -mkdir /folder_name
```