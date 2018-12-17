# 概要 
さまざまなPDBの方法の手順を記載する 
 
既にCDBが作成されていることが前提
<br><br><br>


# 手順 
 
### クローニングによるPDBの作成

#### ①クローニング元のPDB起動
```
ALTER PLUGGABLE DATABASE gendpdb OPEN READ WRITE;
```
><pre>
> プラガブル・データベースが変更されました。
</pre>

<br><br>

#### ①PDB作成
```
CREATE PLUGGABLE DATABASE GENDPDB_2 from GENDPDB
FILE_NAME_CONVERT=('/gendpdb/','/genddb_2/');
```
><pre>
>プラガブル・データベースが作成されました
</pre>
