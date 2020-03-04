# Sprite クラス

[[クラス一覧](Classes) / [rpg_core.js](Classes#rpg_corejs)]

(ver.1.6.2)

定義場所: [rpg_core.js](Classes#rpg_corejs)

**クラスの属性**
- 継承元: [PIXI.Sprite](Classes-PIXI.Sprite)

**関連項目**
- [Bitmap](Classes-Bitmap)
- [Rectangle](Classes-Rectangle)

## フィールド

|名前|型|初期値|説明|
|-|-|-|-|
|voidFilter|[PIXI.filters.VoidFilter](Classes-PIXI.filters.VoidFilter)|new PIXI.filters.VoidFilter()|(Static) |
|_counter|number|0|(Static) 作成されたスプライトの数|
|_bitmap|[Bitmap](Classes-Bitmap)|||
|_frame|[Rectangle](Classes-Rectangle)|new Rectangle()||
|_realFrame|[Rectangle](Classes-Rectangle)|new Rectangle()||
|_blendColor|Array.\<number\>|[0, 0, 0, 0]||
|_colorTone|Array.\<number\>|[0, 0, 0, 0]||
|_canvas||null||
|_context||null||
|_tintTexture||null||
|_isPicture|boolean|false||
|spriteId|number|Sprite._counter++||
|opaque|boolean|false||

## プロパティ

|名前|型|説明|
|-|-|-|
|bitmap|[Bitmap](Classes-Bitmap)||

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)|初期化|
|[update](#update)||
|[move](#move)||
|[setFrame](#setFrame)||
|[getBlendColor](#getBlendColor)||
|[setBlendColor](#setBlendColor)||
|[getColorTone](#getColorTone)||
|[setColorTone](#setColorTone)||
|[_onBitmapLoad](#_onBitmapLoad)||
|[_refresh](#_refresh)||
|[_isInBitmapRect](#_isInBitmapRect)||
|[_needsTint](#_needsTint)||
|[_createTinter](#_createTinter)||
|[_executeTint](#_executeTint)||
|[_renderCanvas](#_renderCanvas)||
|[_speedUpCustomBlendModes](#_speedUpCustomBlendModes)||
|[_renderWebGL](#_renderWebGL)||

***

### initialize

定義: initialize(bitmap)

初期化。コンストラクタから呼ばれる

***

### update

定義: update()

***

### move

定義: move()

***

### setFrame

定義: setFrame()

***

### getBlendColor

定義: getBlendColor()

***

### setBlendColor

定義: setBlendColor()

***

### getColorTone

定義: getColorTone()

***

### setColorTone

定義: setColorTone()

***

### _onBitmapLoad

定義: _onBitmapLoad()

***

### _refresh

定義: _refresh()

***

### _isInBitmapRect

定義: _isInBitmapRect()

***

### _needsTint

定義: _needsTint()

***

### _createTinter

定義: _createTinter()

***

### _executeTint

定義: _executeTint()

***

### _renderCanvas

定義: _renderCanvas()

***

### _speedUpCustomBlendModes

定義: _speedUpCustomBlendModes()

***

### _renderWebGL

定義: _renderWebGL()


