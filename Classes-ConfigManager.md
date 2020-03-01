# ConfigManager クラス

(ver.1.6.2)

設定データの管理

定義場所: [rpg_managers.js](Classes#rpg_managersjs)

**クラスの属性**
- Static クラス

## フィールド

|名前|型|初期値|説明|
|-|-|-|-|
|alwaysDash|boolean|false|(Static) 常にダッシュ|
|commandRemember|boolean|false|(Static) コマンドの記憶|

## プロパティ

|名前|型|初期値|説明|
|-|-|-|-|
|bgmVolume|number|||
|bgsVolume|number|||
|meVolume|number|||
|seVolume|number|||

## メソッド

|名前|説明|
|-|-|
|[load](#load)|設定データの読み込み|
|[save](#save)|設定データの保存|
|[makeData](#makeData)|設定データの作成|
|[applyData](#applyData)||
|[readFlag](#readFlag)||
|[readVolume](#readVolume)||

***

### load

定義: load()

設定データの読み込み

- ローカル環境: save/config.rpgsave から読み込む

***

### save

定義: save()

設定データの保存

***

### makeData

定義: makeData()

設定データの作成。現在設定されている値をオブジェクト形式で返す

save() から呼び出される

#### 戻り値

(object) 設定データ

***

### applyData

定義: applyData()

***

### readFlag

定義: readFlag()

***

### readVolume

定義: readVolume()


