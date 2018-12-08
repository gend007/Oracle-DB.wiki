# 概要 
 
ここでは、Oracle 12c で、よく使用するコマンド一覧を記載する
<br><br><br>

# コマンド一覧
 
 
#### 現在有効なパラメータの値を動的パフォーマンスビューから表示する
```
SELECT * FROM v$parameter;
SELECT * FROM v$parameter2;
```
<br><br>

#### アーカイブログモードの確認
```
SELECT LOG_MODE FROM V$DATABASE;
```
<br><br>


#### アーカイブログ出力先の確認
```
SELECT NAME, VALUE FROM V$PARAMETER WHERE NAME LIKE 'log_archive%';
```
<br><br>


#### アーカイブログモードへ変更する
 
※データベースがmount状態で実行する
```
ALTER DATABASE ARCHIVELOG;
```
<br><br>


#### データベースのmount状態からopen状態にする
```
alter database open;
```
<br><br>


#### 高速リカバリ領域のサイズを指定
```
ALTER SYSTEM SET DB_RECOVERY_FILE_DEST_SIZE = <サイズ>;
```
<br><br>

#### 高速リカバリ領域の場所を指定
```
ALTER SYSTEM SET DB_RECOVERY_FILE_DEST = '<パス>';
```
<br><br>


#### 通常のリストア・ポイントを作成
```
CREATE RESTORE POINT before_upgrade;
```
<br><br>


#### 保証付きリストア・ポイントの作成
```
CREATE RESTORE POINT before_upgrade GUARANTEE FLASHBACK DATABASE;
```
<br><br>




#### Point-in-Timeリカバリ時に使用するアーカイブログ確認
```
SELECT RECID, STAMP, THREAD#, SEQUENCE#, FIRST_CHANGE#, 
       FIRST_TIME, NEXT_CHANGE#
FROM   V$ARCHIVED_LOG
WHERE  RESETLOGS_CHANGE# =
       ( SELECT RESETLOGS_CHANGE#
         FROM   V$DATABASE_INCARNATION
         WHERE  STATUS = 'CURRENT');
```
<br><br>


#### CDB内の各コンテナに関する識別情報の表示
```
SQL > COLUMN NAME FORMAT A8
SQL > SELECT NAME, CON_ID, DBID, CON_UID, GUID FROM V$CONTAINERS ORDER BY CON_ID;
```
<br><br>



#### 各PDBのコンテナID、名前およびステータスの表示
```
SQL > COLUMN PDB_NAME FORMAT A15
SQL > SELECT PDB_ID, PDB_NAME, STATUS FROM DBA_PDBS ORDER BY PDB_ID;
```
<br><br>



#### ALTER SESSION文を使用したコンテナの切り替え
```
ALTER SESSION SET CONTAINER = <PDB名>;
```
<br><br>


#### REDOログのファイル名確認
```
col STATUS format a7
col MEMBER format a35
SELECT GROUP#, STATUS, MEMBER FROM V$LOGFILE;
```
<br><br>


#### REDOロググループがアクティブか確認
```
col STATUS format a10
SELECT GROUP#, MEMBERS, STATUS, ARCHIVED FROM V$LOG;
```
<br><br>


#### データベースインスタンスの状態確認
```
col INSTANCE_NAME format a7
col STATUS format a7
select INSTANCE_NAME,STATUS,STARTUP_TIME from V$instance;
```