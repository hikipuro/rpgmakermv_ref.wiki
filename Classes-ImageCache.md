# ImageCache クラス

(ver.1.6.2)

定義場所: [rpg_core.js](Classes#rpg_corejs)

## フィールド

|名前|型|初期値|説明|
|-|-|-|-|
|limit|number|10 * 1000 * 1000|(Static) |
|_items|object|{}||

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[add](#add)||
|[get](#get)||
|[reserve](#reserve)||
|[releaseReservation](#releaseReservation)||
|[_truncateCache](#_truncateCache)||
|[_mustBeHeld](#_mustBeHeld)||
|[isReady](#isReady)||
|[getErrorBitmap](#getErrorBitmap)||

***

### initialize

定義: initialize()

***

### add

定義: add(key, value)

***

### get

定義: get(key)

***

### reserve

定義: reserve(key, value, reservationId)

***

### releaseReservation

定義: releaseReservation(reservationId)

***

### _truncateCache

定義: _truncateCache()

***

### _mustBeHeld

定義: _mustBeHeld(item)

***

### isReady

定義: isReady()

***

### getErrorBitmap

定義: getErrorBitmap()

