# 概要 
Oracle DBのRMANを使用したバックアップ手順を記載する 
 
なお、本手順は、データベースがアーカイブログモードかつ、OPEN状態でのバックアップ手順となる 
<br><br><br>


# 手順 
 
#### ①RMANコマンドを実行し、ターゲットデータベースにログイン 
```
oracle # rman target /
``` 
<br><br>


#### ②データベースのレベル0の増分バックアップ作成
```
RMAN # BACKUP INCREMENTAL LEVEL 0 DATABASE PLUS ARCHIVELOG;
```
<br><br>


#### ③差分増分バックアップにてレベル1を作成
```
RMAN # BACKUP INCREMENTAL LEVEL 1 DATABASE PLUS ARCHIVELOG;
```



