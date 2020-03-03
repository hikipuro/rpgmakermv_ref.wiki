# ImageManager クラス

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
|cache|[CacheMap](Classes-CacheMap)|new CacheMap(ImageManager)|(Static) |
|_imageCache|[ImageCache](Classes-ImageCache)|new ImageCache()|(Static) |
|_requestQueue|[RequestQueue](Classes-RequestQueue)|new RequestQueue()|(Static) |
|_systemReservationId|number|Utils.generateRuntimeId()|(Static) |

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

***

### loadAnimation

定義: loadAnimation(filename, hue)

***

### loadBattleback1

定義: loadBattleback1(filename, hue)

***

### loadBattleback2

定義: loadBattleback2(filename, hue)

***

### loadEnemy

定義: loadEnemy(filename, hue)

***

### loadCharacter

定義: loadCharacter(filename, hue)

***

### loadFace

定義: loadFace(filename, hue)

***

### loadParallax

定義: loadParallax(filename, hue)

***

### loadPicture

定義: loadPicture(filename, hue)

***

### loadSvActor

定義: loadSvActor(filename, hue)

***

### loadSvEnemy

定義: loadSvEnemy(filename, hue)

***

### loadSystem

定義: loadSystem(filename, hue)

***

### loadTileset

定義: loadTileset(filename, hue)

***

### loadTitle1

定義: loadTitle1(filename, hue)

***

### loadTitle2

定義: loadTitle2(filename, hue)

***

### loadBitmap

定義: loadBitmap(folder, filename, hue, smooth)

***

### loadEmptyBitmap

定義: loadEmptyBitmap()

***

### loadNormalBitmap

定義: loadNormalBitmap(path, hue)

***

### clear

定義: clear()

***

### isReady

定義: isReady()

***

### isObjectCharacter

定義: isObjectCharacter(filename)

***

### isBigCharacter

定義: isBigCharacter(filename)

***

### isZeroParallax

定義: isZeroParallax(filename)

***

### reserveAnimation

定義: reserveAnimation(filename, hue, reservationId)

***

### reserveBattleback1

定義: reserveBattleback1(filename, hue, reservationId)

***

### reserveBattleback2

定義: reserveBattleback2(filename, hue, reservationId)

***

### reserveEnemy

定義: reserveEnemy(filename, hue, reservationId)

***

### reserveCharacter

定義: reserveCharacter(filename, hue, reservationId)

***

### reserveFace

定義: reserveFace(filename, hue, reservationId)

***

### reserveParallax

定義: reserveParallax(filename, hue, reservationId)

***

### reservePicture

定義: reservePicture(filename, hue, reservationId)

***

### reserveSvActor

定義: reserveSvActor(filename, hue, reservationId)

***

### reserveSvEnemy

定義: reserveSvEnemy(filename, hue, reservationId)

***

### reserveSystem

定義: reserveSystem(filename, hue, reservationId)

***

### reserveTileset

定義: reserveTileset(filename, hue, reservationId)

***

### reserveTitle1

定義: reserveTitle1(filename, hue, reservationId)

***

### reserveTitle2

定義: reserveTitle2(filename, hue, reservationId)

***

### reserveBitmap

定義: reserveBitmap(folder, filename, hue, smooth, reservationId)

***

### reserveNormalBitmap

定義: reserveNormalBitmap(path, hue, reservationId)

***

### releaseReservation

定義: releaseReservation(reservationId)

***

### setDefaultReservationId

定義: setDefaultReservationId(reservationId)

***

### requestAnimation

定義: requestAnimation(filename, hue)

***

### requestBattleback1

定義: requestBattleback1(filename, hue)

***

### requestBattleback2

定義: requestBattleback2(filename, hue)

***

### requestEnemy

定義: requestEnemy(filename, hue)

***

### requestCharacter

定義: requestCharacter(filename, hue)

***

### requestFace

定義: requestFace(filename, hue)

***

### requestParallax

定義: requestParallax(filename, hue)

***

### requestPicture

定義: requestPicture(filename, hue)

***

### requestSvActor

定義: requestSvActor(filename, hue)

***

### requestSvEnemy

定義: requestSvEnemy(filename, hue)

***

### requestSystem

定義: requestSystem(filename, hue)

***

### requestTileset

定義: requestTileset(filename, hue)

***

### requestTitle1

定義: requestTitle1(filename, hue)

***

### requestTitle2

定義: requestTitle2(filename, hue)

***

### requestBitmap

定義: requestBitmap(folder, filename, hue, smooth)

***

### requestNormalBitmap

定義: requestNormalBitmap(path, hue)

***

### update

定義: update()

***

### clearRequest

定義: clearRequest()


