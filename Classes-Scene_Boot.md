# Scene_Boot クラス

(ver.1.6.2)

ゲームの初期化用のシーン

定義場所: rpg_scenes.js

**クラスの属性**
- 継承元: [Scene_Base](Classes-Scene_Base)

## フィールド

|名前|初期値|説明|
|-|-|-|
|_startDate|Date.now()|開始日時|

## メソッド

|名前                                            |説明|
|-----------------------------------------------|-|
|[initialize](#initialize)                      |初期化|
|[create](#create)                              ||
|[loadSystemWindowImage](#loadSystemWindowImage)||
|[loadSystemImages](#loadSystemImages)          ||
|[isReady](#isReady)                            ||
|[isGameFontLoaded](#isGameFontLoaded)          ||
|[start](#start)                                ||
|[updateDocumentTitle](#updateDocumentTitle)    |ページのタイトルを更新する|
|[checkPlayerLocation](#checkPlayerLocation)    |プレイヤーの初期位置がセットされているか確認|

***

### initialize

定義: initialize()

***

### create

定義: create()

***

### loadSystemWindowImage

定義: loadSystemWindowImage()

***

### loadSystemImages

定義: loadSystemImages()

***

### isReady

定義: isReady()

***

### isGameFontLoaded

定義: isGameFontLoaded()

***

### start

定義: start()

***

### updateDocumentTitle

定義: updateDocumentTitle()

ページのタイトルを更新する

document.title = $dataSystem.gameTitle;

***

### checkPlayerLocation

定義: checkPlayerLocation()

プレイヤーの初期位置がセットされているか確認

初期位置がセットされていない場合、例外を投げる
