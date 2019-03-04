RDD主要分成兩種操作，轉換(Transformation)和行動(Actions)操作。轉換操作指的是對已存在的RDD或資料操作，並回傳一個新的RDD( 例如map()或是filter() )，行動操作則是做檔案中的運算( 例如first()或是count() )，並回傳RDD以外的資料型態。<br>
對於Spark來講處理轉換和操作機制差別很大，有些會關係到資源被占用的多寡，所以分別兩者之間的差異是蠻重要的。

# 轉換(Transfomations)操作
***
轉換操作是對既有的資料或RDD操作並回傳RDD，例如下者：
```
val inputRDD = sc.textFile("text.txt")
val filterRDD = inputRDD.filter( line => line.contains("temperature") )
```
inputRDD, filterRDD都是RDD型態的配置
***
其他也有一些function回傳的是RDD<br>
* map(func):經由func函式處理後，回傳新的數據結構
* flatMap(func):和map()相似，但回傳數據只有扁化後的型態，因為是先做map在做flatten
* filter(func):經由func函式，找到對應為true的資料回傳
* sample(withReplacement, frac, seed):根據給的seed，回傳其中的frac數據
```
val test = input.sample(false , 0.5)
```
test會得到input隨機50%的數據
* eeeee