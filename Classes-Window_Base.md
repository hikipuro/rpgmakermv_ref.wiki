# Window_Base クラス

[[クラス一覧](Classes) / [rpg_windows.js](Classes#rpg_windowsjs)]

(ver.1.6.2)

すべてのウインドウの親クラス

定義場所: [rpg_windows.js](Classes#rpg_windowsjs)

**クラスの属性**
- 継承元: [Window](Classes-Window)

## フィールド

|名前                 |型       |初期値                    |説明|
|--------------------|---------|-------------------------|-|
|_iconWidth          |number   |32                       |(Static) |
|_iconHeight         |number   |32                       |(Static) |
|_faceWidth          |number   |144                      |(Static) |
|_faceHeight         |number   |144                      |(Static) |
|_opening            |boolean  |false                    ||
|_closing            |boolean  |false                    ||
|_dimmerSprite       | |null                    ||

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)|初期化|
|[lineHeight](#lineHeight)||
|[standardFontFace](#standardFontFace)||
|[standardFontSize](#standardFontSize)||
|[standardPadding](#standardPadding)||
|[textPadding](#textPadding)||
|[standardBackOpacity](#standardBackOpacity)||
|[loadWindowskin](#loadWindowskin)||
|[updatePadding](#updatePadding)||
|[updateBackOpacity](#updateBackOpacity)||
|[contentsWidth](#contentsWidth)||
|[contentsHeight](#contentsHeight)||
|[fittingHeight](#fittingHeight)||
|[updateTone](#updateTone)||
|[createContents](#createContents)||
|[resetFontSettings](#resetFontSettings)||
|[resetTextColor](#resetTextColor)||
|[update](#update)||
|[updateOpen](#updateOpen)||
|[updateClose](#updateClose)||
|[open](#open)||
|[close](#close)||
|[isOpening](#isOpening)||
|[isClosing](#isClosing)||
|[show](#show)||
|[hide](#hide)||
|[activate](#activate)||
|[deactivate](#deactivate)||
|[textColor](#textColor)|テキストの色を取得|
|[normalColor](#normalColor)||
|[systemColor](#systemColor)||
|[crisisColor](#crisisColor)||
|[deathColor](#deathColor)||
|[gaugeBackColor](#gaugeBackColor)||
|[hpGaugeColor1](#hpGaugeColor1)||
|[hpGaugeColor2](#hpGaugeColor2)||
|[mpGaugeColor1](#mpGaugeColor1)||
|[mpGaugeColor2](#mpGaugeColor2)||
|[mpCostColor](#mpCostColor)||
|[powerUpColor](#powerUpColor)||
|[powerDownColor](#powerDownColor)||
|[tpGaugeColor1](#tpGaugeColor1)||
|[tpGaugeColor2](#tpGaugeColor2)||
|[tpCostColor](#tpCostColor)||
|[pendingColor](#pendingColor)||
|[translucentOpacity](#translucentOpacity)||
|[changeTextColor](#changeTextColor)||
|[changePaintOpacity](#changePaintOpacity)||
|[drawText](#drawText)||
|[textWidth](#textWidth)||
|[drawTextEx](#drawTextEx)||
|[convertEscapeCharacters](#convertEscapeCharacters)||
|[actorName](#actorName)||
|[partyMemberName](#partyMemberName)||
|[processCharacter](#processCharacter)||
|[processNormalCharacter](#processNormalCharacter)||
|[processNewLine](#processNewLine)||
|[processNewPage](#processNewPage)||
|[obtainEscapeCode](#obtainEscapeCode)||
|[obtainEscapeParam](#obtainEscapeParam)||
|[processEscapeCharacter](#processEscapeCharacter)||
|[processDrawIcon](#processDrawIcon)||
|[makeFontBigger](#makeFontBigger)||
|[makeFontSmaller](#makeFontSmaller)||
|[calcTextHeight](#calcTextHeight)||
|[drawIcon](#drawIcon)||
|[drawFace](#drawFace)||
|[drawCharacter](#drawCharacter)||
|[drawGauge](#drawGauge)||
|[hpColor](#hpColor)||
|[mpColor](#mpColor)||
|[tpColor](#tpColor)||
|[drawActorCharacter](#drawActorCharacter)||
|[drawActorFace](#drawActorFace)||
|[drawActorName](#drawActorName)||
|[drawActorClass](#drawActorClass)||
|[drawActorNickname](#drawActorNickname)||
|[drawActorLevel](#drawActorLevel)||
|[drawActorIcons](#drawActorIcons)||
|[drawCurrentAndMax](#drawCurrentAndMax)||
|[drawActorHp](#drawActorHp)||
|[drawActorMp](#drawActorMp)||
|[drawActorTp](#drawActorTp)||
|[drawActorSimpleStatus](#drawActorSimpleStatus)||
|[drawItemName](#drawItemName)||
|[drawCurrencyValue](#drawCurrencyValue)||
|[paramchangeTextColor](#paramchangeTextColor)||
|[setBackgroundType](#setBackgroundType)||
|[showBackgroundDimmer](#showBackgroundDimmer)||
|[hideBackgroundDimmer](#hideBackgroundDimmer)||
|[updateBackgroundDimmer](#updateBackgroundDimmer)||
|[refreshDimmerBitmap](#refreshDimmerBitmap)||
|[dimColor1](#dimColor1)||
|[dimColor2](#dimColor2)||
|[canvasToLocalX](#canvasToLocalX)|Canvas 座標からローカル座標へ変換 (X)|
|[canvasToLocalY](#canvasToLocalY)|Canvas 座標からローカル座標へ変換 (Y)|
|[reserveFaceImages](#reserveFaceImages)||

***

### initialize

定義: initialize(x, y, width, height)

初期化。コンストラクタから呼ばれる

***

### lineHeight

定義: lineHeight()

#### 戻り値

数値の 36 で固定

***

### standardFontFace

定義: standardFontFace()

***

### standardFontSize

定義: standardFontSize()

#### 戻り値

数値の 28 で固定

***

### standardPadding

定義: standardPadding()

#### 戻り値

数値の 18 で固定

***

### textPadding

定義: textPadding()

#### 戻り値

数値の 6 で固定

***

### standardBackOpacity

定義: standardBackOpacity()

#### 戻り値

数値の 192 で固定

***

### loadWindowskin

定義: loadWindowskin()

```js
this.windowskin = ImageManager.loadSystem('Window');
```

***

### updatePadding

定義: updatePadding()

***

### updateBackOpacity

定義: updateBackOpacity()

***

### contentsWidth

定義: contentsWidth()

***

### contentsHeight

定義: contentsHeight()

***

### fittingHeight

定義: fittingHeight()

***

### updateTone

定義: updateTone()

***

### createContents

定義: createContents()

***

### resetFontSettings

定義: resetFontSettings()

***

### resetTextColor

定義: resetTextColor()

***

### update

定義: update()

***

### updateOpen

定義: updateOpen()

***

### updateClose

定義: updateClose()

***

### open

定義: open()

***

### close

定義: close()

***

### isOpening

定義: isOpening()

***

### isClosing

定義: isClosing()

***

### show

定義: show()

***

### hide

定義: hide()

***

### activate

定義: activate()

***

### deactivate

定義: deactivate()

***

### textColor

定義: textColor(n)

テキストの色を取得

img/system/Window.png の次の座標から色を取得する

- X 座標: 96 + (n % 8) * 12 + 6
- Y 座標: 144 + Math.floor(n / 8) * 12 + 6

|引数|型    |説明|
|---|------|-|
|n  |number|色の番号|

***

### normalColor

定義: normalColor()

***

### systemColor

定義: systemColor()

***

### crisisColor

定義: crisisColor()

***

### deathColor

定義: deathColor()

***

### gaugeBackColor

定義: gaugeBackColor()

***

### hpGaugeColor1

定義: hpGaugeColor1()

***

### hpGaugeColor2

定義: hpGaugeColor2()

***

### mpGaugeColor1

定義: mpGaugeColor1()

***

### mpGaugeColor2

定義: mpGaugeColor2()

***

### mpCostColor

定義: mpCostColor()

***

### powerUpColor

定義: powerUpColor()

***

### powerDownColor

定義: powerDownColor()

***

### tpGaugeColor1

定義: tpGaugeColor1()

***

### tpGaugeColor2

定義: tpGaugeColor2()

***

### tpCostColor

定義: tpCostColor()

***

### pendingColor

定義: pendingColor()

***

### translucentOpacity

定義: translucentOpacity()

#### 戻り値

(number) 160

***

### changeTextColor

定義: changeTextColor()

***

### changePaintOpacity

定義: changePaintOpacity()

***

### drawText

定義: drawText()

***

### textWidth

定義: textWidth()

***

### drawTextEx

定義: drawTextEx()

***

### convertEscapeCharacters

定義: convertEscapeCharacters()

***

### actorName

定義: actorName()

***

### partyMemberName

定義: partyMemberName()

***

### processCharacter

定義: processCharacter()

***

### processNormalCharacter

定義: processNormalCharacter()

***

### processNewLine

定義: processNewLine()

***

### processNewPage

定義: processNewPage()

***

### obtainEscapeCode

定義: obtainEscapeCode()

***

### obtainEscapeParam

定義: obtainEscapeParam()

***

### processEscapeCharacter

定義: processEscapeCharacter()

***

### processDrawIcon

定義: processDrawIcon()

***

### makeFontBigger

定義: makeFontBigger()

***

### makeFontSmaller

定義: makeFontSmaller()

***

### calcTextHeight

定義: calcTextHeight()

***

### drawIcon

定義: drawIcon()

***

### drawFace

定義: drawFace()

***

### drawCharacter

定義: drawCharacter()

***

### drawGauge

定義: drawGauge()

***

### hpColor

定義: hpColor()

***

### mpColor

定義: mpColor()

***

### tpColor

定義: tpColor()

***

### drawActorCharacter

定義: drawActorCharacter()

***

### drawActorFace

定義: drawActorFace()

***

### drawActorName

定義: drawActorName()

***

### drawActorClass

定義: drawActorClass()

***

### drawActorNickname

定義: drawActorNickname()

***

### drawActorLevel

定義: drawActorLevel()

***

### drawActorIcons

定義: drawActorIcons()

***

### drawCurrentAndMax

定義: drawCurrentAndMax()

***

### drawActorHp

定義: drawActorHp()

***

### drawActorMp

定義: drawActorMp()

***

### drawActorTp

定義: drawActorTp()

***

### drawActorSimpleStatus

定義: drawActorSimpleStatus()

***

### drawItemName

定義: drawItemName()

***

### drawCurrencyValue

定義: drawCurrencyValue()

***

### paramchangeTextColor

定義: paramchangeTextColor()

***

### setBackgroundType

定義: setBackgroundType()

***

### showBackgroundDimmer

定義: showBackgroundDimmer()

***

### hideBackgroundDimmer

定義: hideBackgroundDimmer()

***

### updateBackgroundDimmer

定義: updateBackgroundDimmer()

***

### refreshDimmerBitmap

定義: refreshDimmerBitmap()

***

### dimColor1

定義: dimColor1()

#### 戻り値

(string) "rgba(0, 0, 0, 0.6)"

***

### dimColor2

定義: dimColor2()

#### 戻り値

(string) "rgba(0, 0, 0, 0)"

***

### canvasToLocalX

定義: canvasToLocalX(x)

Canvas 座標からローカル座標へ変換 (X)

|引数|型     |説明|
|---|-------|-|
|x  |number |Canvas の X 座標|

***

### canvasToLocalY

定義: canvasToLocalY(y)

Canvas 座標からローカル座標へ変換 (Y)

|引数|型     |説明|
|---|-------|-|
|y  |number |Canvas の Y 座標|

***

### reserveFaceImages

定義: reserveFaceImages()


