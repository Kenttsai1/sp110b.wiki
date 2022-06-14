## SQLite創建數據庫

### 語法
sqlite3 命令的基本語法如下：
```
$ sqlite3 DatabaseName . db

通常情況下，數據庫名稱在RDBMS 內應該是唯一的。

另外我們也可以使用.open來建立新的數據庫文件：

sqlite >. open test . db
上面的命令創建了數據庫文件test.db，位於sqlite3 命令同一目錄下。

打開已存在數據庫也是用.open命令，以上命令如果test.db存在則直接會打開，不存在就創建它。
```


## 實例
```如果您想創建一個新的數據庫<testDB.db>，SQLITE3 語句如下所示：

$ sqlite3 testDB . db
 SQLite version 3.7 . 15.2 2013 - 01 - 09 11 : 53 : 05 Enter ".help" for instructions
 Enter SQL statements terminated with a ";" 
sqlite >  
  

```
上面的命令將在當前目錄下創建一個文件testDB.db。該文件將被SQLite 引擎用作數據庫。如果您已經註意到sqlite3 命令在成功創建數據庫文件之後，將提供一個sqlite>提示符。

一旦數據庫被創建，您就可以使用SQLite 的.databases命令來檢查它是否在數據庫列表中，如下所示：
```
sqlite >. databases
seq name file
--- --------------- ---------------------- 0     main              / home / sqlite / testDB . db    
```
您可以使用SQLite .quit命令退出sqlite 提示符，如下所示：
```
sqlite >. quit
$

```

## .dump 命令
可以在命令提示符中使用SQLite .dump點命令來導出完整的數據庫在一個文本文件中，如下所示：
```

$sqlite3 testDB . db . dump > testDB . sql 

```
上面的命令將轉換整個testDB.db數據庫的內容到SQLite 的語句中，並將其轉儲到ASCII 文本文件testDB.sql中。您可以通過簡單的方式從生成的testDB.sql 恢復，如下所示：
```

$sqlite3 testDB . db < testDB . sql
```
## 來源
[SQLite創建數據庫](https://www.runoob.com/sqlite/sqlite-create-database.html)

