MapReduce主要分成兩部分，Mapper和Reducer
## Mapper
Mapper主要的功能就是將資料做前置處理切割，把他變成我們所需要的前置資料<br>
例如下面所示：
```
這是一組key-value的資料
(0,0067011990999991950051507004.....9999999N9+00001+9999999999....)
(106,0067011990999991950051507004.....9999999N9+00221+9999999999....)
(212,0067011990999991949051507004.....9999999N9-00111+9999999999....)
(318,0067011990999991949051507004.....9999999N9+01111+9999999999....)
```

***

我們要在裡面找到我們所需資料年份和溫度<br>
在裡面value的部分有看到 ...1950...+0000...的地方我們將他每一筆的此部分都擷取下來會變成
```
(1950,0)
(1950,22)
(1949,-11)
(1949,111)
```

***

而map函數在進行reduce之前會先用key-value的方式分群
```
(1949,[-11,111])
(1950,[0,22])
```


***

在此教學開始前，先下載[Apache-Hadoop](https://mvnrepository.com/artifact/org.apache.hadoop/hadoop-mapreduce-client-core/3.2.0)的jar檔匯入封包<br>
之後就可以開始寫code了

***

在實作MapReduce前，我們需要一個[測試文件](https://github.com/twilighthook/HadoopNote/blob/master/hadoop/LasTempData.txt)<br>


MapReduce的程式碼主要分成三個：Mapper、Redcuer、MapReduce<br>
我們先來實作Mapper
```

```