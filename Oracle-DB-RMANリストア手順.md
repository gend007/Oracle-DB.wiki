# 概要 
Oracle DBのRMANを使用したリストア手順を記載する 
 
なお、本手順は、DBが正常に停止でき、mount状態までできることを想定とした手順となる 
<br><br><br>
# 手順 
 
#### ①RMANコマンドを実行し、ターゲットデータベースにログイン 
```
oracle # rman target /
``` 
#### ②リストア実行する前に、ターゲットデータベースをシャットダウンし、マウント状態にする 
```
RMAN # shutdown normal
```
 ><pre>
> データベースがクローズしました
> データベースがディスマウントされました。
> Oracleインスタンスがシャットダウンしました
></pre> 
 
```
RMAN # startup mount
``` 
><pre> 
> ターゲット・データベースに接続しました(起動していません)。 
> Oracleインスタンスが起動しました 
> データベースがマウントされました。 
> 
> システム・グローバル領域の合計は、    763363328バイトです。 
> 
> Fixed Size                     8625368バイト 
> Variable Size                557843240バイト 
> Database Buffers             192937984バイト 
> Redo Buffers                   3956736バイト 
></pre> 
 
#### ③バックアップセットからリストア実行 
 
```
RMAN # RESTORE DATABASE;
```
><pre>
> restoreを18-10-13で開始しています
> チャネル: ORA_DISK_1が割り当てられました
> チャネルORA_DISK_1: SID=35 デバイス・タイプ=DISK
> 
> チャネルORA_DISK_1: データファイル・バックアップ・セットのリストアを開始しています
> チャネルORA_DISK_1: バックアップ・セットからリストアするデータファイルを指定しています
> チャネルORA_DISK_1: データファイル00001を/DATA/genddb/system01.dbfにリストアしています
> チャネルORA_DISK_1: データファイル00002を/DATA/genddb/sysaux01.dbfにリストアしています
> チャネルORA_DISK_1: データファイル00003を/DATA/genddb/undotbs01.dbfにリストアしています
> チャネルORA_DISK_1: データファイル00004を/DATA/genddb/users01.dbfにリストアしています
> チャネルORA_DISK_1: バックアップ・ピース/u01/app/oracle/product/12.2.0/db_1/dbs/33tfhp4p_1_1から読取り中です
> チャネルORA_DISK_1: ピース・ハンドル=/u01/app/oracle/product/12.2.0/db_1/dbs/33tfhp4p_1_1 タグ=TAG20181013T063257
> チャネルORA_DISK_1: バックアップ・ピース1がリストアされました
> チャネルORA_DISK_1: リストアが完了しました。経過時間: 00:02:28
> restoreを18-10-13で終了しました
></pre>
 
#### ④データベースのリカバリ実行 
 
```
RMAN # RECOVER DATABASE;
```

><pre>
> ecoverを18-10-13で開始しています
> チャネルORA_DISK_1の使用
> 
> メディア・リカバリを開始しています
> 
> スレッド1 (順序35)のアーカイブ・ログは、ファイル/DATA/genddb/redo02.logとしてディスクにすでに存在します
> アーカイブ・ログ・ファイル名=/DATA/genddb/redo02.log スレッド=1 順序=35
> メディア・リカバリが完了しました。経過時間: 00:00:01
> recoverを18-10-13で終了しました
></pre>

 
#### ⑤リセットログ付きでデータベースオープン
```
RMAN # ALTER DATABASE OPEN RESETLOGS;
``` 

><pre>
> 文が処理されました
></pre>



