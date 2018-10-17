# 概要 
フラッシュバックデータベースを使用するための設定手順を記載する 
 
高速リカバリ領域を事前に設定しておくこと
<br><br><br>


# 手順 
 
#### ①sqlplusを起動し、SYSDBA権限でターゲットデータベースにログイン 
```
oracle # sqlplus / as sysdba
``` 
<br><br>


#### ②フラッシュバックの期間の設定（オプション）
```
SQL # ALTER SYSTEM SET DB_FLASHBACK_RETENTION_TARGET=<数字> SCOPE=BOTH;
``` 
<br><br>


#### ③データベース全体でフラッシュバック・データベースを有効
```
SQL # ALTER DATABASE FLASHBACK ON;
```
><pre>
>データベースが変更されました。
></pre>

<br><br>

