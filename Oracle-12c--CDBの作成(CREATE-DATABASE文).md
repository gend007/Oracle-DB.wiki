# 概要 
CREATE DATABASE文によるCDB作成手順を記載する 
 

<br><br><br>


# 手順 
 
#### ①環境変数ORACLE_SID設定
```
export ORACLE_SID=<SID>
```
<br><br>



#### ②初期化パラメータファイル（PFILE）作成
```
$ORACLE_HOME/dbs/init<SID>.ora
```
><pre>
>※推奨される最低限の初期化パラメータ  
>DB_NAME=<SID>  
>ENABLE_PLUGGABLE_DATABASE=true
></pre>

<br><br>


#### ③インスタンスへの接続 
```
sqlplus / as sysdba
```
><pre>
>Connected to an idle instance.
></pre>

<br><br>


#### ④サーバー・パラメータ・ファイルの作成 
```
CREATE SPFILE FROM PFILE='$ORACLE_HOME/dbs/init<SID>.ora'
```


<br><br>



#### ⑤インスタンスへ起動 
```
STARTUP NOMOUNT
```

<br><br>



#### ⑥CREATE DATABASE文を使用したCDBの作成  
```
※OMFを使用したCDBの作成  
CREATE DATABASE <SID>
USER SYS IDENTIFIED BY <パスワード>
USER SYSTEM IDENTIFIED BY <パスワード>
CHARACTER SET JA16EUCTILDE
NATIONAL CHARACTER SET AL16UTF16
EXTENT MANAGEMENT LOCAL
DEFAULT TABLESPACE users
DEFAULT TEMPORARY TABLESPACE temp
UNDO TABLESPACE undotbs1
ENABLE PLUGGABLE DATABASE
```

<br><br>


####  ⑦catcdb.sqlスクリプト実行
```
@?/rdbms/admin/catcdb.sql
```
><pre>
>・以下のプロンプトが表示されるので、パラメータ1にログ・ファイル・ディレクトリを、パラメータ2にログ・ファイル名を入力する。
>Enter value for 1: /tmp
>Enter value for 2: create_cdb.log
>  
>・以下のプロンプトが表示されるので、管理者パスワードおよび一時表領域名を入力する。
>Enter new password for SYS: ********
>Enter new password for SYSTEM: ********
>Enter temporary tablespace name: TEMP
></pre>