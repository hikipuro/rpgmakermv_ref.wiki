# Scene_Base クラス

[[クラス一覧](Classes)]

(ver.1.6.2)

すべてのシーンの親クラス

定義場所: [rpg_scenes.js](Classes#rpg_scenesjs)

**クラスの属性**
- 継承元: [Stage](Classes-Stage)

## フィールド

|名前                 |型       |初期値                    |説明|
|--------------------|---------|-------------------------|-|
|_active             |boolean  |false                    |シーンがアクティブかどうか|
|_fadeSign           |number   |0                        |フェードイン・アウトの方向 (フェードイン: 1, フェードアウト: -1)|
|_fadeDuration       |number   |0                        |フェードイン・アウトの残り時間 (フレーム数)|
|_fadeSprite         |[ScreenSprite](Classes-ScreenSprite)|null|フェードイン・アウトで使用するスプライト|
|_imageReservationId |number   |Utils.generateRuntimeId()||
|_windowLayer        |[WindowLayer](Classes-WindowLayer)|undefined|ウインドウのレイヤー|

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)|初期化|
|[attachReservation](#attachReservation)||
|[detachReservation](#detachReservation)||
|[create](#create)|シーンを作成する|
|[isActive](#isActive)|シーンがアクティブか確認|
|[isReady](#isReady)|シーンが開始可能か確認|
|[start](#start)|シーンを開始する|
|[update](#update)|シーンを更新する|
|[stop](#stop)|シーンを停止する|
|[isBusy](#isBusy)|シーンが処理中か確認|
|[terminate](#terminate)|シーンを終了する|
|[createWindowLayer](#createWindowLayer)|ウインドウレイヤーを作成する|
|[addWindow](#addWindow)|ウインドウを追加する|
|[startFadeIn](#startFadeIn)|画面をフェードイン|
|[startFadeOut](#startFadeOut)|画面をフェードアウト|
|[createFadeSprite](#createFadeSprite)|フェードイン・アウト用のスプライトを作成|
|[updateFade](#updateFade)|フェードイン・アウトの色を更新|
|[updateChildren](#updateChildren)|子要素を更新|
|[popScene](#popScene)|シーンのスタックからポップして 1 つ前のシーンに戻す|
|[checkGameover](#checkGameover)|ゲームオーバーの確認|
|[fadeOutAll](#fadeOutAll)|画面、音声をフェードアウト|
|[fadeSpeed](#fadeSpeed)|フェードの速度を返す|
|[slowFadeSpeed](#slowFadeSpeed)|フェードの速度を返す (遅いフェード)|

***

### initialize

定義: initialize()

初期化

コンストラクタから呼ばれる

***

### attachReservation

定義: attachReservation()

***

### detachReservation

定義: detachReservation()

***

### create

定義: create()

シーンを作成する

Scene_Base では空の実装。継承先で実装する

***

### isActive

定義: isActive()

シーンがアクティブか確認

#### 戻り値

- アクティブ: true
- 非アクティブ: false

***

### isReady

定義: isReady()

シーンが開始可能か確認

#### 戻り値

- 開始可能: true
- それ以外: false

***

### start

定義: start()

シーンを開始する

```js
this._active = true;
```

***

### update

定義: update()

シーンを更新する。毎フレーム呼ばれる

```js
this.updateFade();
this.updateChildren();
```

***

### stop

定義: stop()

シーンを開始する

```js
this._active = false;
```

***

### isBusy

定義: isBusy()

シーンが処理中か確認

```js
return this._fadeDuration > 0;
```

#### 戻り値

- 処理中: true
- それ以外: false

***

### terminate

定義: terminate()

シーンを終了する。他のシーンに遷移する前に呼ばれる

Scene_Base では空の実装。継承先で実装する

***

### createWindowLayer

定義: createWindowLayer()

ウインドウレイヤーを作成する (ウインドウを表示するためのコンテナ)。

#### 関連項目
- [WindowLayer](Classes-WindowLayer)

***

### addWindow

定義: addWindow(window)

ウインドウレイヤーに引数で指定されたウインドウを追加する

|引数|型|説明|
|-|-|-|
|window|PIXI.DisplayObject|追加するウインドウ|

***

### startFadeIn

定義: startFadeIn(duration, white)

画面をフェードイン

|引数|型|デフォルト値|説明|
|-|-|-|-|
|duration|number|30|フェードインの時間 (フレーム数)|
|white|boolean|false|白: true, 黒: false|

***

### startFadeOut

定義: startFadeOut(duration, white)

画面をフェードアウト

|引数|型|デフォルト値|説明|
|-|-|-|-|
|duration|number|30|フェードアウトの時間 (フレーム数)|
|white|boolean|false|白: true, 黒: false|

***

### createFadeSprite

定義: createFadeSprite(white)

フェードイン・アウト用のスプライトを作成

|引数|型|デフォルト値|説明|
|-|-|-|-|
|white|boolean|false|白: true, 黒: false|

***

### updateFade

定義: updateFade()

フェードイン・アウトの色を更新する。 [update](#update)() から毎フレーム呼ばれる

- _fadeDuration が 0 より大きい場合、フェードの色を更新する
- updateFade() が呼ばれる度に _fadeDuration をデクリメントする

***

### updateChildren

定義: updateChildren()

子要素を更新する。 [update](#update)() から毎フレーム呼ばれる

- 子要素の update() を呼び出す

***

### popScene

定義: popScene()

シーンのスタックからポップして 1 つ前のシーンに戻す

```js
SceneManager.pop();
```

***

### checkGameover

定義: checkGameover()

ゲームオーバーの確認。ゲームオーバー時は [Scene_Gameover](Classes-Scene_Gameover) に遷移する

- $gameParty.isAllDead() が true の場合のみ
  - SceneManager.goto(Scene_Gameover) を呼び出す

***

### fadeOutAll

定義: fadeOutAll()

画面、音声をフェードアウトする

slowFadeSpeed() の速度でフェードアウト

***

### fadeSpeed

定義: fadeSpeed()

フェードの速度を返す

#### 戻り値

(number) 24

***

### slowFadeSpeed

定義: slowFadeSpeed()

フェードの速度を返す (遅いフェード)

#### 戻り値

(number) fadeSpeed() * 2
