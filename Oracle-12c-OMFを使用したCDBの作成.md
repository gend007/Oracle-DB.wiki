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