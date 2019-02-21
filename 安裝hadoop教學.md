這篇文章主要是教如何安裝hadoop，在上方的wiki連結有一些hadoop或是HDFS的一些文章(((持續更新中

***

在安裝hadoop前，須先了解hadoop是一個分散式架構，它本身是一個主從式架構(master-slave)，由master下達指令，讓slave運行達到分散式運行，藉此增加處理效能<br>
所以在實作時需要有兩台以上的電腦，可以用vm代替，此文章的demo是用linux(ubuntu)在VMware上實作<br>

## 1. 新增用戶群組

首先在兩台電腦皆設置新的使用者hadoopuser，歸屬於hadoopgroup的群組，並設定密碼<br>
```
sudo addgroup Hadoop
sudo adduser -ingroup hadoop hadoopuser
sudo passwd hadoopuser
```

## 2. 設定SSH網路連接

接下來切換至 hadoopuser設定SSH網路協定<br>
在這邊要先將hadoopuser加入sudoers文件才有權限設置<br>
(修改文件前先安裝vim     sudo apt-get install vim)<br>
進到超級使用者權限->增加文件修改權限
```
su –
chmod u+w /etc/sudoers
在root ALL=(ALL) ALL下面新增hadoopuser ALL=(ALL) ALL
```

***

切換至hadoopuser<br>
```
su – hadoopuser
```
打開 hostname 檔案，將一台改為 master，另一台改為 slave1<br>
```
sudo vim /etc/hostname
```
或是使用
```
sudo hostname master
```
來做更改<br>

***

接下來新增IP和主機名稱的對應<br>
```
sudo vim /etc/hosts
192.168.100.100 master
192.168.100.101 slave1
```
在這裡可以用
```
ip addr
```
來得知ip位置


## 3. 設定SSH連線
master必須使用SSH經金鑰認證，將工作分配給各個slave，要產生一組key，作為SSH密碼登入。

此時先安裝SSH
```
sudo apt-get install ssh
```

安裝完成後就生成一組金鑰
```
ssh-keygen -t rsa -P ""
```

並且將金鑰複製給slave1
```
cp ~/.ssh/id_rsa.pub ~/.ssh/authorized_keys
scp -r ~/.ssh slave1:~/
```

設定完後，用 master 試試可否連線至 slave1，成功的話就會看到 @ 後面變成 slave1 了
```
ssh slave1
```

## 4. 安裝JAVA
可以用下面這段安裝default的JAVA
```
sudo apt install default-jdk
```
安裝後可以用指令查看JAVA安裝版本
```
java -version
```
## 5. 安裝hadoop
這邊安裝的是hadoop3.2.0版本
[可以先到官網下載](https://www.apache.org/dyn/closer.cgi/hadoop/common/hadoop-3.2.0/hadoop-3.2.0-src.tar.gz)
接下來就可以開始安裝了
安裝前先到要安裝的位置
```
sudo tar -zxvf hadoop-2.6.0.tar.gz
```
然後需要一個位置放hdfs(分散式儲存系統)