# Utils クラス

(ver.1.6.2)

ユーティリティメソッドが等が定義されています。

**クラスの属性**
- Static クラス

## フィールド

|名前|初期値|説明|
|-|-|-|
|RPGMAKER_NAME|"MV"|RPGツクールの名前|
|RPGMAKER_VERSION|"1.6.1"|RPGツクールのバージョン|
|_id|1||
|_supportPassiveEvent|null||

## メソッド

|名前|説明|
|-|-|
|[isOptionValid](#isOptionValid)||

### isOptionValid

定義: isOptionValid(name)

引数で指定されたオプション名が URL 末尾の location.search に含まれているか確認する

#### 引数

- name: オプションの名前

#### 戻り値

- 含まれている場合: true
- 含まれていない場合: false