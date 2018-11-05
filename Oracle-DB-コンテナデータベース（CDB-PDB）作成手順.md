# 概要 
Oracle DBのCDB/PDBの手順を記載する 
 
CDB作成はDBCAサイレントインストールを使用、PDBはSQLPLUSを使用して作成する
<br><br><br>


# 手順 
 
#### ①DBCAのレスポンスファイル編集
```
（以下の項目をtrueにする）
createAsContainerDatabase=true
``` 


<br><br>


 
#### ③DBCAにてCDB作成
```

``` 


<br><br>


#### ②DBCAにてサイレント実行
```
oracle # dbca -silent -createdatabase -responsefile /home/oracle/response/dbca.rsp
```
><pre>
>SYSユーザー・パスワードを入力してください:
>
>SYSTEMユーザー・パスワードを入力してください:
>Oracleインスタンスの作成および起動中
>1%完了
>4%完了
>データベース・ファイルの作成中
>8%完了
>データ・ディクショナリ・ビューの作成中
>10%完了
>（略）
></pre>


<br><br>