# Window_Base クラス

(ver.1.6.2)

すべてのウインドウの親クラス

定義場所: rpg_windows.js

**クラスの属性**
- 継承元: [Window](Classes-Window)

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[Window_Base._iconWidth](#Window_Base._iconWidth)||
|[Window_Base._iconHeight](#Window_Base._iconHeight)||
|[Window_Base._faceWidth](#Window_Base._faceWidth)||
|[Window_Base._faceHeight](#Window_Base._faceHeight)||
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
|[textColor](#textColor)||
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
|[canvasToLocalX](#canvasToLocalX)||
|[canvasToLocalY](#canvasToLocalY)||
|[reserveFaceImages](#reserveFaceImages)||

