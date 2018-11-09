# ■Oeacle 12cのWindows環境へのインストール手順
<br>

#### ①Oracle DB 12cをサイレントインストール

##### 1.1.OUIレスポンスファイル修正
```
以下のファイルをテキストで編集
<インストールモジュールパス>/database/db_install.rsp
 
※修正ポイント（例：）
・インストールタイプ
oracle.install.option=INSTALL_DB_SWONLY
・インストールグループ
UNIX_GROUP_NAME=oinstall
・インベントリパス
INVENTORY_LOCATION=/u01/app/oraInventory
・ORACLEホーム設定
ORACLE_HOME=/u01/app/oracle/product/12.2.0/db_1
・ORACLEベース設定
ORACLE_BASE=/u01/app/oracle
・インストールエディション
oracle.install.db.InstallEdition=EE
・OracleHomeユーザ
oracle.install.OracleHomeUserName=oracle
oracle.install.OracleHomeUserPassword=kamemiya007
```
<br>

##### 1.2. コマンドプロンプトを起動後 OUIサイレント実行
```
C:\ cd  <インストールモジュールパス>
C:\ setup -silent -noconfig -responseFile /home/oracle/response/db.rsp
```
※EMのリスナー設定がされていない旨のメッセージが表示されるが問題なし  
※SYSのパスワード入力を求められるので、入力すること
