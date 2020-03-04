# ImageManager クラス

[[クラス一覧](Classes)]

(ver.1.6.2)

定義場所: [rpg_managers.js](Classes#rpg_managersjs)

**クラスの属性**
- Static クラス

**関連項目**
- [CacheMap](Classes-CacheMap)
- [ImageCache](Classes-ImageCache)
- [RequestQueue](Classes-RequestQueue)

## フィールド

|名前|型|初期値|説明|
|-|-|-|-|
|cache|[CacheMap](Classes-CacheMap)|new CacheMap(ImageManager)|(Static) おそらく未使用。画像キャッシュ管理には _imageCache を使用する|
|_imageCache|[ImageCache](Classes-ImageCache)|new ImageCache()|(Static) |
|_requestQueue|[RequestQueue](Classes-RequestQueue)|new RequestQueue()|(Static) |
|_systemReservationId|number|Utils.[generateRuntimeId](Classes-Utils#generateRuntimeId)()|(Static) |

## メソッド

|名前|説明|
|-|-|
|[_generateCacheKey](#_generateCacheKey)||
|[loadAnimation](#loadAnimation)||
|[loadBattleback1](#loadBattleback1)||
|[loadBattleback2](#loadBattleback2)||
|[loadEnemy](#loadEnemy)||
|[loadCharacter](#loadCharacter)||
|[loadFace](#loadFace)||
|[loadParallax](#loadParallax)||
|[loadPicture](#loadPicture)||
|[loadSvActor](#loadSvActor)||
|[loadSvEnemy](#loadSvEnemy)||
|[loadSystem](#loadSystem)||
|[loadTileset](#loadTileset)||
|[loadTitle1](#loadTitle1)||
|[loadTitle2](#loadTitle2)||
|[loadBitmap](#loadBitmap)||
|[loadEmptyBitmap](#loadEmptyBitmap)||
|[loadNormalBitmap](#loadNormalBitmap)||
|[clear](#clear)||
|[isReady](#isReady)||
|[isObjectCharacter](#isObjectCharacter)||
|[isBigCharacter](#isBigCharacter)||
|[isZeroParallax](#isZeroParallax)||
|[reserveAnimation](#reserveAnimation)||
|[reserveBattleback1](#reserveBattleback1)||
|[reserveBattleback2](#reserveBattleback2)||
|[reserveEnemy](#reserveEnemy)||
|[reserveCharacter](#reserveCharacter)||
|[reserveFace](#reserveFace)||
|[reserveParallax](#reserveParallax)||
|[reservePicture](#reservePicture)||
|[reserveSvActor](#reserveSvActor)||
|[reserveSvEnemy](#reserveSvEnemy)||
|[reserveSystem](#reserveSystem)||
|[reserveTileset](#reserveTileset)||
|[reserveTitle1](#reserveTitle1)||
|[reserveTitle2](#reserveTitle2)||
|[reserveBitmap](#reserveBitmap)||
|[reserveNormalBitmap](#reserveNormalBitmap)||
|[releaseReservation](#releaseReservation)||
|[setDefaultReservationId](#setDefaultReservationId)||
|[requestAnimation](#requestAnimation)||
|[requestBattleback1](#requestBattleback1)||
|[requestBattleback2](#requestBattleback2)||
|[requestEnemy](#requestEnemy)||
|[requestCharacter](#requestCharacter)||
|[requestFace](#requestFace)||
|[requestParallax](#requestParallax)||
|[requestPicture](#requestPicture)||
|[requestSvActor](#requestSvActor)||
|[requestSvEnemy](#requestSvEnemy)||
|[requestSystem](#requestSystem)||
|[requestTileset](#requestTileset)||
|[requestTitle1](#requestTitle1)||
|[requestTitle2](#requestTitle2)||
|[requestBitmap](#requestBitmap)||
|[requestNormalBitmap](#requestNormalBitmap)||
|[update](#update)||
|[clearRequest](#clearRequest)||

***

### _generateCacheKey

定義: _generateCacheKey(path, hue)

|引数|型|説明|
|-|-|-|
|path|string||
|hue|number||

***

### loadAnimation

定義: loadAnimation(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadBattleback1

定義: loadBattleback1(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadBattleback2

定義: loadBattleback2(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadEnemy

定義: loadEnemy(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadCharacter

定義: loadCharacter(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadFace

定義: loadFace(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadParallax

定義: loadParallax(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadPicture

定義: loadPicture(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadSvActor

定義: loadSvActor(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadSvEnemy

定義: loadSvEnemy(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadSystem

定義: loadSystem(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadTileset

定義: loadTileset(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadTitle1

定義: loadTitle1(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadTitle2

定義: loadTitle2(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### loadBitmap

定義: loadBitmap(folder, filename, hue, smooth)

|引数|型|説明|
|-|-|-|
|folder|string|フォルダ名|
|filename|string|ファイル名|
|hue|number||
|smooth|boolean||

***

### loadEmptyBitmap

定義: loadEmptyBitmap()

***

### loadNormalBitmap

定義: loadNormalBitmap(path, hue)

|引数|型|説明|
|-|-|-|
|path|string||
|hue|number||

***

### clear

定義: clear()

***

### isReady

定義: isReady()

***

### isObjectCharacter

定義: isObjectCharacter(filename)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|

***

### isBigCharacter

定義: isBigCharacter(filename)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|

***

### isZeroParallax

定義: isZeroParallax(filename)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|

***

### reserveAnimation

定義: reserveAnimation(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveBattleback1

定義: reserveBattleback1(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveBattleback2

定義: reserveBattleback2(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveEnemy

定義: reserveEnemy(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveCharacter

定義: reserveCharacter(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveFace

定義: reserveFace(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveParallax

定義: reserveParallax(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reservePicture

定義: reservePicture(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveSvActor

定義: reserveSvActor(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveSvEnemy

定義: reserveSvEnemy(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveSystem

定義: reserveSystem(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveTileset

定義: reserveTileset(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveTitle1

定義: reserveTitle1(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveTitle2

定義: reserveTitle2(filename, hue, reservationId)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||
|reservationId|number||

***

### reserveBitmap

定義: reserveBitmap(folder, filename, hue, smooth, reservationId)

|引数|型|説明|
|-|-|-|
|folder|string|フォルダ名|
|filename|string|ファイル名|
|hue|number||
|smooth|boolean||
|reservationId|number||

***

### reserveNormalBitmap

定義: reserveNormalBitmap(path, hue, reservationId)

|引数|型|説明|
|-|-|-|
|path|string||
|hue|number||
|reservationId|number||

***

### releaseReservation

定義: releaseReservation(reservationId)

|引数|型|説明|
|-|-|-|
|reservationId|number||

***

### setDefaultReservationId

定義: setDefaultReservationId(reservationId)

|引数|型|説明|
|-|-|-|
|reservationId|number||

***

### requestAnimation

定義: requestAnimation(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestBattleback1

定義: requestBattleback1(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestBattleback2

定義: requestBattleback2(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestEnemy

定義: requestEnemy(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestCharacter

定義: requestCharacter(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestFace

定義: requestFace(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestParallax

定義: requestParallax(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestPicture

定義: requestPicture(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestSvActor

定義: requestSvActor(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestSvEnemy

定義: requestSvEnemy(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestSystem

定義: requestSystem(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestTileset

定義: requestTileset(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestTitle1

定義: requestTitle1(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestTitle2

定義: requestTitle2(filename, hue)

|引数|型|説明|
|-|-|-|
|filename|string|ファイル名|
|hue|number||

***

### requestBitmap

定義: requestBitmap(folder, filename, hue, smooth)

|引数|型|説明|
|-|-|-|
|folder|string|フォルダ名|
|filename|string|ファイル名|
|hue|number||
|smooth|boolean||

***

### requestNormalBitmap

定義: requestNormalBitmap(path, hue)

|引数|型|説明|
|-|-|-|
|path|string||
|hue|number||

***

### update

定義: update()

***

### clearRequest

定義: clearRequest()


