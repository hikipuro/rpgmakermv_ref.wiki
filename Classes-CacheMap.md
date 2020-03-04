# CacheMap クラス

[[クラス一覧](Classes) / [rpg_core.js](Classes#rpg_corejs)]

(ver.1.6.2)

画像・音声等のリソースをキャッシュする

定義場所: [rpg_core.js](Classes#rpg_corejs)

**関連項目**
- [CacheEntry](Classes-CacheEntry)
- [ImageManager](Classes-ImageManager)

## フィールド

|名前|型|初期値|説明|
|-|-|-|-|
|manager||||
|_inner||{}||
|_lastRemovedEntries||{}||
|updateTicks|number|0||
|lastCheckTTL|number|0||
|delayCheckTTL|number|100.0||
|updateSeconds|number|Date.now()||

## メソッド

|名前|説明|
|-|-|
|[コンストラクタ](#コンストラクタ)|CacheMap インスタンスを作成する|
|[checkTTL](#checkTTL)||
|[getItem](#getItem)||
|[clear](#clear)||
|[setItem](#setItem)||
|[update](#update)||

***

### コンストラクタ

定義: new CacheMap(manager)

|引数|型|説明|
|-|-|-|
|manager|||

***

### checkTTL

定義: checkTTL()

***

### getItem

定義: getItem(key)

|引数|型|説明|
|-|-|-|
|key|||

***

### clear

定義: clear()

***

### setItem

定義: setItem(key, item)

|引数|型|説明|
|-|-|-|
|key|||
|item|||

***

### update

定義: update(ticks, delta)

|引数|型|説明|
|-|-|-|
|ticks|||
|delta|||
