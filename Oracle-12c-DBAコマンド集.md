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
LTER SYSTEM SET DB_RECOVERY_FILE_DEST = '<パス>';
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