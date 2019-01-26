# 概要 
Oracle DBのコマンドベースによるCDB手順を記載する 
 
※OMFを使用しCDBを作成
<br><br><br>


# 手順 
 
#### ①ORACLE_SID環境変数の設定
```
export ORACLE_SID=orcl2
``` 

<br><br>

#### ②パスワードファイルの作成
```
（既存環境からコピーする場合）
cd $ORACLE_HOME/dbs
cp -p orapworcl orapworcl2
``` 

<br><br>


#### ③初期化パラメータファイルを作成
```
（既存環境からコピーする場合）
cp -p init.ora initorcl2.ora
``` 
><per>
>※初期化パラメータファイルには以下の内容を記載する
>  
>db_name='ORCL2'
</per>


<br><br>

#### ④SQLPLUSにてSYSDBA権限で接続
```
export NLS_LANG=AMERICAN_AMERICA.UTF8
sqlplus / as sysdba
``` 


<br><br>



#### ⑤SPFILEを作成
```
CREATE SPFILE FROM PFILE;
``` 
><per>
>File created.
</per>


<br><br>



#### ⑥インスタンスをNOMUNTモードで起動
```
STARTUP NOMOUNT
``` 
><per>
>ORACLE instance started.
>  
>Total System Global Area  268435456 bytes
>Fixed Size                  8619496 bytes
>Variable Size             201329176 bytes
>Database Buffers           50331648 bytes
>Redo Buffers                8155136 bytes
</per>


<br><br>


#### ⑦OMF、enable_pluggable_databaseの初期化パラメータ設定
```
alter system set DB_CREATE_FILE_DEST='/home/oracle/DATA03';
alter system set enable_pluggable_database=true scope=spfile;
``` 
><per>
>システムが変更されました。
</per>


<br><br>


#### ⑧DBを再起動
```
shutdown immediate
startup nomount
``` 
><per>
>ORA-01507: database not mounted
> 
> 
>ORACLE instance shut down.
> 
>ORACLE instance started.
> 
>Total System Global Area  318767104 bytes
>Fixed Size                  8792152 bytes
>Variable Size             251660200 bytes
>Database Buffers           50331648 bytes
>Redo Buffers                7983104 bytes
</per>


<br><br>



#### ⑨CDB作成
```
CREATE DATABASE ORCL2 ENABLE PLUGGABLE DATABASE;
```
><per>
>Database created.
</per>

