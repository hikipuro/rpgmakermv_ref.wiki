# Window クラス

(ver.1.6.2)

定義場所: [rpg_core.js](Classes#rpg_corejs)

**クラスの属性**
- 継承元: [PIXI.Container](Classes-PIXI.Container)

## フィールド

|名前                 |型       |初期値                    |説明|
|--------------------|---------|-------------------------|-|
|_isWindow           |boolean  |true                    ||
|_windowskin         |   |null                    ||
|_width              |number  |0                        ||
|_height             |number  |0                        ||
|_cursorRect         |Rectangle  |new Rectangle()       ||
|_openness           |number  |255                      ||
|_animationCount     |number  |0                        ||
|_padding            |number  |18                       ||
|_margin             |number  |4                        ||
|_colorTone          |Array.\<number\> |[0, 0, 0]       ||
|_windowSpriteContainer|      |null                        ||
|_windowBackSprite     |      |null                        ||
|_windowCursorSprite   |      |null                        ||
|_windowFrameSprite    |      |null                        ||
|_windowContentsSprite |      |null                        ||
|_windowArrowSprites   |      |[]                          ||
|_windowPauseSignSprite|      |null                        ||
|origin                |Point |new Point()                 ||
|active                |boolean|true                        ||
|downArrowVisible      |boolean|false                       ||
|upArrowVisible        |boolean|false                       ||
|pause                 |boolean|false                       ||

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[update](#update)||
|[move](#move)||
|[isOpen](#isOpen)||
|[isClosed](#isClosed)||
|[setCursorRect](#setCursorRect)||
|[setTone](#setTone)||
|[addChildToBack](#addChildToBack)||
|[updateTransform](#updateTransform)||
|[_createAllParts](#_createAllParts)||
|[_onWindowskinLoad](#_onWindowskinLoad)||
|[_refreshAllParts](#_refreshAllParts)||
|[_refreshBack](#_refreshBack)||
|[_refreshFrame](#_refreshFrame)||
|[_refreshCursor](#_refreshCursor)||
|[_refreshContents](#_refreshContents)||
|[_refreshArrows](#_refreshArrows)||
|[_refreshPauseSign](#_refreshPauseSign)||
|[_updateCursor](#_updateCursor)||
|[_updateContents](#_updateContents)||
|[_updateArrows](#_updateArrows)||
|[_updatePauseSign](#_updatePauseSign)||

