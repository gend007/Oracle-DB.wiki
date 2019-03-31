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

