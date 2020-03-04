# RequestQueue クラス

[[クラス一覧](Classes)]

(ver.1.6.2)

ビットマップの読み込みリクエストをキューで管理する

定義場所: [rpg_core.js](Classes#rpg_corejs)

**関連項目**
- [Bitmap](Classes-Bitmap)

## フィールド

|名前|型|初期値|説明|
|-|-|-|-|
|_queue|Array.\<object\>|undefined|キューの内容|

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)|初期化|
|[enqueue](#enqueue)|キューに項目を追加する|
|[update](#update)|キューの内容を更新する|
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
|value|[Bitmap](Classes-Bitmap)|項目のデータ|

```js
this._queue.push({
  key: key,
  value: value,
});
```

***

### update

定義: update()

キューの内容を更新する

- _queue 配列が空の場合: なにもしない
- _queue[0].value.[isRequestReady](Classes-Bitmap#isRequestReady)() が true の場合
  - _queue[0] を配列から取り除く
  - _queue[1].value.[startRequest](Classes-Bitmap#startRequest)()
- _queue[0].value.[isRequestReady](Classes-Bitmap#isRequestReady)() が false の場合
  - _queue[0].value.[startRequest](Classes-Bitmap#startRequest)()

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
