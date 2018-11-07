# 概要 
Oracle DBのアプリケーションコンテナの手順を記載する 
 
前提として、既にCDBが作成され、オープン状態であること
<br><br><br>


# 手順 
 
#### ①SQLPLUSでコンテナのルートへ接続
```
oracle # sqlplus / as sysdba
``` 


<br><br>




#### ②アプリケーションコンテナの作成
```
SQL > CREATE PLUGGABLE DATABASE gendapp AS APPLICATION CONTAINER ADMIN USER gendadm IDENTIFIED BY gendadm 
FILE_NAME_CONVERT = ('/u01/app/oracle/oradata/genddb/pdbseed', '/home/oracle/DATA/gendapp');
``` 


<br><br>



#### ③アプリケーションコンテナの確認
```
SQL > COLUMN NAME FORMAT A8
SQL > SELECT NAME, CON_ID, DBID, CON_UID, GUID FROM V$CONTAINERS ORDER BY CON_ID;
```
><pre>
    PDB_ID PDB_NAME        STATUS
---------- --------------- ------------------------------
         2 PDB$SEED        NORMAL
         3 GENDPDB         NORMAL
         4 GENDAPP         NEW
</pre>


<br><br>
