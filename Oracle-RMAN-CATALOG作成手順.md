# 概要 
Oracle RMAN カタログの作成手順を記載する 
 
<br><br><br>

# 手順 
#### ①sqlplusを起動し、SYSDBA権限でカタログ作成用データベースにログイン 
```
oracle # sqlplus / as sysdba
``` 

<br><br>

#### ②リカバリ・カタログ用のユーザ作成
```
（ユーザ作成）
SQL # CREATE USER <ユーザID> IDENTIFIED BY <パスワード>
DEFAULT TABLESPACE USERS 
TEMPORARY TABLESPACE TEMP
QUOTA UNLIMITED ON USERS;

（カタログ管理用の権限を付与）
SQL # GRANT recovery_catalog_owner TO <ユーザID>
```


<br><br>


#### ③RMANを起動し、カタログ用ユーザでリカバリカタログに接続
```
SQL # rman catalog <ユーザID>/<パスワード>@<SID>
```

<br><br>


#### ④カタログの作成
```
RMAN # CREATE CATALOG;
```
><pre>
> リカバリ・カタログが作成されました。
</pre>


<br><br>



#### ⑤ターゲットデータベースに接続
```
SQL # rman target / catalog <ユーザID>/<パスワード>@<SID>
```

<br><br>


#### ⑥ターゲットデータベースをリカバリカタログに登録
```
RMAN # REGISTER DATABASE;
```
><pre>
>データベースがリカバリ・カタログに登録されました。
>リカバリ・カタログの完全再同期を開始しています
>完全再同期が完了しました
</pre>



<br><br>



#### ⑦リカバリカタログに登録されたか確認
```
RMAN # REPORT SCHEMA;
```



<br><br>