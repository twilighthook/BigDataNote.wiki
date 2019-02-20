# HadoopNote
The hadoop note [https://github.com/twilighthook/HadoopNote/wiki]


這篇文章主要是教如何安裝hadoop，在上方的wiki連結有一些hadoop或是HDFS的一些文章(((持續更新中

***

在安裝hadoop前，須先了解hadoop是一個分散式架構，它本身是一個主從式架構(master-slave)，由master下達指令，讓slave運行達到分散式運行，藉此增加處理效能<br>
所以在實作時需要有兩台以上的電腦，可以用vm代替，此文章的demo是用linux(ubuntu)在VMware上實作<br>

## 1. 新增用戶群組

首先在兩台電腦皆設置新的使用者hadoopuser，歸屬於hadoopgroup的群組，並設定密碼<br>
sudo addgroup Hadoop<br>
sudo adduser -ingroup hadoop hadoopuser<br>
sudo passwd hadoopuser<br>

## 2. 設定SSH網路連接

接下來切換至 hadoopuser設定SSH網路協定<br>
在這邊要先將hadoopuser加入sudoers文件才有權限設置<br>
(修改文件前先安裝vim     sudo apt-get install vim)<br>
su –  ((進到超級使用者<br>
chmod u+w /etc/sudoers  ((增加文件修改權限<br>
在root ALL=(ALL) ALL下面新增hadoopuser ALL=(ALL) ALL<br>

***

切換至hadoopuser<br>
su – hadoopuser<br>
打開 hostname 檔案，將一台改為 master，另一台改為 slave1<br>
sudo vim /etc/hostname<br>
或是使用sudo hostname master來做更改<br>

***

接下來新增IP和主機名稱的對應<br>
sudo vim /etc/hosts<br>
10.240.0.4 master<br>
10.240.0.5 slave1<br>

## 3. 設定SSH連線

