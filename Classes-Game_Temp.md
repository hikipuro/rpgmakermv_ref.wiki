# Game_Temp クラス

[[クラス一覧](Classes)]

(ver.1.6.2)

セーブデータに含まれない、一時データを扱う

- グローバル変数の $gameTemp からインスタンスにアクセスする

定義場所: [rpg_objects.js](Classes#rpg_objectsjs)

**関連項目**
- [グローバル変数一覧](GlobalVariables)

## フィールド

|名前           |型|初期値|説明|
|--------------|-|-|-|
|_isPlaytest   |boolean|Utils.[isOptionValid](Classes-Utils#isOptionValid)('test')|テストモード|
|_commonEventId|number|0||
|_destinationX ||null||
|_destinationY ||null||

## メソッド

|名前                      |説明|
|-------------------------|-|
|[initialize](#initialize)|初期化|
|[isPlaytest](#isPlaytest)||
|[reserveCommonEvent](#reserveCommonEvent)||
|[clearCommonEvent](#clearCommonEvent)||
|[isCommonEventReserved](#isCommonEventReserved)||
|[reservedCommonEvent](#reservedCommonEvent)||
|[setDestination](#setDestination)||
|[clearDestination](#clearDestination)||
|[isDestinationValid](#isDestinationValid)|目的地が有効か確認する|
|[destinationX](#destinationX)||
|[destinationY](#destinationY)||

***

### initialize

定義: initialize()

初期化。コンストラクタから呼び出される

***

### isPlaytest

定義: isPlaytest()

***

### reserveCommonEvent

定義: reserveCommonEvent(commonEventId)

***

### clearCommonEvent

定義: clearCommonEvent()

***

### isCommonEventReserved

定義: isCommonEventReserved()

***

### reservedCommonEvent

定義: reservedCommonEvent()

***

### setDestination

定義: setDestination(x, y)

***

### clearDestination

定義: clearDestination()

***

### isDestinationValid

定義: isDestinationValid()

目的地が有効か確認する

#### 戻り値

(boolean)

- 有効な目的地: true
- 無効な目的地: false

***

### destinationX

定義: destinationX()

***

### destinationY

定義: destinationY()

