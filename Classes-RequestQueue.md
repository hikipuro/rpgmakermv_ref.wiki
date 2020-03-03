# RequestQueue クラス

(ver.1.6.2)

定義場所: [rpg_core.js](Classes#rpg_corejs)

**関連項目**
- [Bitmap](Classes-Bitmap)

## フィールド

|名前|型|初期値|説明|
|-|-|-|-|
|_queue|Array|undefined||

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)|初期化|
|[enqueue](#enqueue)|キューに項目を追加する|
|[update](#update)||
|[raisePriority](#raisePriority)|指定された項目の優先度を上げる|
|[clear](#clear)|キューをクリアする|

***

### initialize

定義: initialize()

初期化。コンストラクタから呼ばれる

```js
this._queue = [];
```

***

### enqueue

定義: enqueue(key, value)

キューに項目を追加する

- _queue 配列に項目を追加する

|引数|型|説明|
|-|-|-|
|key|string|項目のキー|
|value|[Bitmap](Classes-Bitmap)||

```js
this._queue.push({
  key: key,
  value: value,
});
```

***

### update

定義: update()

***

### raisePriority

定義: raisePriority(key)

引数で指定された項目の優先度を上げる

- _queue 配列の先頭に項目を移動する

|引数|型|説明|
|-|-|-|
|key|string|項目のキー|

***

### clear

定義: clear()

キューをクリアする

```js
this._queue.splice(0);
```
