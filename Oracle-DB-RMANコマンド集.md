# 概要 
 
RMANでよく使用するコマンドについての一覧
 
 
# コマンド一覧
 
#### バックアップセット一覧の表示
```
RMAN # list backup;
```
```
RMAN # list backup summary;
```
<br><br>



#### イメージコピー一覧の表示
```
RMAN # list copy;
```
<br><br>



#### バックアップの削除
```
RMAN # delete backupset <バックアップセットKey>
```
<br><br>

#### 制御ファイルおよびサーバー・パラメータ・ファイルの自動バックアップをON
```
RMAN # CONFIGURE CONTROLFILE AUTOBACKUP ON;
```
<br><br>


#### バックアップの最適化
```
RMAN # CONFIGURE BACKUP OPTIMIZATION ON;
```
<br><br>


#### バックアップの保存ポリシー設定
```
RMAN # CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF <保存日数> DAYS;
```
<br><br>

#### 保存ポリシーに基づいて不要になったアーカイブ・ログ自動削除
```
RMAN # CONFIGURE ARCHIVELOG DELETION POLICY TO NONE;
```
<br><br>


#### データベース全体バックアップを実行
 
※データベースがARCHIVELOGモードであること
```
RMAN # BACKUP DATABASE PLUS ARCHIVELOG;
```
<br><br>


#### データベース全体バックアップを実行後、アーカイブログ削除
 
※データベースがARCHIVELOGモードであること
```
RMAN # BACKUP DATABASE PLUS ARCHIVELOG DELETE ALL INPUT;
```
<br><br>


#### バックアップ・セットのクロスチェック
```
RMAN # CROSSCHECK BACKUP;
```
<br><br>

#### バックアップのステータスを使用不可にする
```
RMAN # CHANGE BACKUPSET <バックアップセットkey> UNAVAILABLE;
```
<br><br>


#### バックアップのステータスを使用可にする
```
RMAN # CHANGE BACKUPSET <バックアップセットkey> AVAILABLE;
```
<br><br>

#### 不要なバックアップを削除
```
RMAN # DELETE OBSOLETE;
```
<br><br>


#### データベースのレベル0の増分バックアップ作成
```
RMAN # BACKUP INCREMENTAL LEVEL 0 DATABASE;
　
（アーカイブログ、フォーマット指定、タグ指定版）
RMAN # BACKUP INCREMENTAL LEVEL 0 DATABASE PLUS ARCHIVELOG format "<パス>" TAG <タグ名>
```
<br><br>


#### 差分増分バックアップにてレベル1を作成
```
RMAN # BACKUP INCREMENTAL LEVEL 1 DATABASE;
 
（アーカイブログ、フォーマット指定、タグ指定版）
RMAN # BACKUP INCREMENTAL LEVEL 1 DATABASE PLUS ARCHIVELOG format "<パス>" TAG <タグ名>
```
<br><br>


#### 累積増分バックアップにてレベル1を作成
```
RMAN # BACKUP INCREMENTAL LEVEL 1 CUMULATIVE DATABASE;

```
<br><br>


#### バックアップセットの全削除
```
RMAN # DELETE BACKUP;
```
<br><br>



#### リストア・ポイントの表示
```
RMAN # LIST RESTORE POINT ALL;
```
<br><br>


#### アーカイブREDOログの削除方針を有効
```
※ 以下はアーカイブログを２回ディスクにバックアップ後に削除する設定
RMAN # CONFIGURE ARCHIVELOG DELETION POLICY TO BACKED UP 2 TIMES TO DISK;
```
<br><br>





#### アーカイブREDOログの手動削除
```
RMAN # DELETE ARCHIVELOG ALL;
```
<br><br>



#### PDBのバックアップ
```
（CDBのルートの状態で実行）
RMAN > BACKUP PLUGGABLE DATABASE gendpdb;
```
<br><br>



#### CDBのバックアップ
```
（CDBのルートの状態で実行）
RMAN > BACKUP DATABASE ROOT;
```
<br><br>


#### PDBのリストア
```
（CDBのルートの状態で実行）
RMAN > ALTER PLUGGABLE DATABASE gendpdb CLOSE;
RMAN > RESTORE PLUGGABLE DATABASE gendpdb;
RMAN > RECOVER PLUGGABLE DATABASE gendpdb;
RMAN > ALTER PLUGGABLE DATABASE gendpdb OPEN;
```
<br><br>