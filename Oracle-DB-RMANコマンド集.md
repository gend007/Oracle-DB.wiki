# 概要 
 
RMANでよく使用するコマンドについての一覧
 
 
# コマンド一覧
 
#### バックアップ一覧の表示
```
RMAN # list backup;
```
```
RMAN # list backup summary;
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
