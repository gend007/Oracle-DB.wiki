# 概要 
Oracle DBのインスタンス削除手順を記載する 
 
 
<br><br><br>
# 手順 
 
#### ①SQLPLUSへSYSDBA権限にてログイン 
```
oracle # sqlplus / as sysdba
``` 

<br><br>


#### ②削除対象のDBをマウントモードで起動 
```
SQL> startup mount
``` 
><pre>
>ORACLEインスタンスが起動しました。
> 
>Total System Global Area 1048576000 bytes
>Fixed Size                  8628640 bytes
>Variable Size             721421920 bytes
>Database Buffers          310378496 bytes
>Redo Buffers                8146944 bytes
>データベースがマウントされました。
</pre>

<br><br>


#### ③接続制限モードの設定 
```
SQL> ALTER SYSTEM ENABLE RESTRICTED SESSION;
``` 
><pre>
>システムが変更されました。
</pre>

<br><br>


#### ④DB削除実行
```
SQL> DROP DATABASE;
``` 
><pre>
>データベースが削除されました。
> 
>Oracle Database 12c Enterprise Edition Release 12.2.0.1.0 - 64bit Productionとの接続が切断されました。
</pre>