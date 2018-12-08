# 概要  
オンラインREDOログファイルのリカバリ手順を記載する  
なお、当手順は、アーカイブログモードでの手順となる

<br><br><br>


### アーカイブされている、非アクティブのオンラインREDOログ・グループのリカバリ手順
 
#### ①データベースをMOUNTモードで起動する
```
SQL > startup mount
``` 


<br><br>


#### ②破損したオンラインREDOロググループの再初期化
```
SQL > ALTER DATABASE CLEAR LOGFILE GROUP <対象のグループID>;
``` 


<br><br>


