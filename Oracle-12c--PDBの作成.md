# 概要 
さまざまなPDBの方法の手順を記載する 
 
####・既にCDBが作成されていることが前提
####・CDBへルート接続で実施する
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


<br><br><br>


### 切断されたPDBの接続によるPDBの作成 

#### ①PDBのクローズ
```
ALTER PLUGGABLE DATABASE gendpdb_2 close immediate;
```
><pre>
> プラガブル・データベースが変更されました。
</pre>

<br><br>

#### ②XMLファイルへのPDBの情報出力
```
ALTER PLUGGABLE DATABASE gendpdb_2 UNPLUG INTO '/oracle/data/salespdb.xml';
```
><pre>
> プラガブル・データベースが変更されました。
</pre>

<br><br>

#### ③CDBへ接続できることの検証
```
SET SERVEROUTPUT ON
DECLARE
  compatible CONSTANT VARCHAR2(3) := 
    CASE DBMS_PDB.CHECK_PLUG_COMPATIBILITY(
           pdb_descr_file => '/home/oracle/metadata/gendpdb_2.xml',
           pdb_name       => 'gendpdb_3')
    WHEN TRUE THEN 'YES'
    ELSE 'NO'
END;
BEGIN
  DBMS_OUTPUT.PUT_LINE(compatible);
END;
/
```
><pre>
>YES
> 
>PL/SQLプロシージャが正常に完了しました。
</pre>

<br><br>


#### ④PDBの作成
```
CREATE PLUGGABLE DATABASE gendpdb_3 USING '/home/oracle/metadata/gendpdb_2.xml' 
  NOCOPY 
  TEMPFILE REUSE;
```
><pre>
> プラガブル・データベースが作成されました。
</pre>

<br><br>