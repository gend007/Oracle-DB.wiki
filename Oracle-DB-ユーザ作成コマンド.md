# Oracle DB のユーザ作成コマンド
```
CREATE USER <ユーザID> IDENTIFIED BY <パスワード>
DEFAULT TABLESPACE USERS 
TEMPORARY TABLESPACE TEMP
QUOTA UNLIMITED ON USERS;
```


# ロール作成
```
CREATE ROLE <ロール名>;
GRANT CREATE SESSION,
      CREATE TABLE,
      CREATE VIEW,
      CREATE SEQUENCE,
      CREATE SYNONYM
TO dicdic_role;
```


# ロール付与
```
GRANT <ロール名> TO <ユーザID>;
```


# CDBの共通ユーザ作成
```
CREATE USER C##<ユーザID> IDENTIFIED BY <パスワード>
```