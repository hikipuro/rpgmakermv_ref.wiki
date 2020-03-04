# Window_Selectable クラス

[[クラス一覧](Classes) / [rpg_windows.js](Classes#rpg_windowsjs)]

(ver.1.6.2)

カーソルの移動とスクロール機能が付いたウインドウ

定義場所: [rpg_windows.js](Classes#rpg_windowsjs)

**クラスの属性**
- 継承元: [Window_Base](Classes-Window_Base)

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[index](#index)||
|[cursorFixed](#cursorFixed)||
|[setCursorFixed](#setCursorFixed)||
|[cursorAll](#cursorAll)||
|[setCursorAll](#setCursorAll)||
|[maxCols](#maxCols)||
|[maxItems](#maxItems)||
|[spacing](#spacing)||
|[itemWidth](#itemWidth)||
|[itemHeight](#itemHeight)||
|[maxRows](#maxRows)||
|[activate](#activate)||
|[deactivate](#deactivate)||
|[select](#select)||
|[deselect](#deselect)||
|[reselect](#reselect)||
|[row](#row)||
|[topRow](#topRow)||
|[maxTopRow](#maxTopRow)||
|[setTopRow](#setTopRow)||
|[resetScroll](#resetScroll)||
|[maxPageRows](#maxPageRows)||
|[maxPageItems](#maxPageItems)||
|[isHorizontal](#isHorizontal)||
|[bottomRow](#bottomRow)||
|[setBottomRow](#setBottomRow)||
|[topIndex](#topIndex)||
|[itemRect](#itemRect)||
|[itemRectForText](#itemRectForText)||
|[setHelpWindow](#setHelpWindow)||
|[showHelpWindow](#showHelpWindow)||
|[hideHelpWindow](#hideHelpWindow)||
|[setHandler](#setHandler)||
|[isHandled](#isHandled)||
|[callHandler](#callHandler)||
|[isOpenAndActive](#isOpenAndActive)||
|[isCursorMovable](#isCursorMovable)||
|[cursorDown](#cursorDown)||
|[cursorUp](#cursorUp)||
|[cursorRight](#cursorRight)||
|[cursorLeft](#cursorLeft)||
|[cursorPagedown](#cursorPagedown)||
|[cursorPageup](#cursorPageup)||
|[scrollDown](#scrollDown)||
|[scrollUp](#scrollUp)||
|[update](#update)||
|[updateArrows](#updateArrows)||
|[processCursorMove](#processCursorMove)||
|[processHandling](#processHandling)||
|[processWheel](#processWheel)||
|[processTouch](#processTouch)||
|[isTouchedInsideFrame](#isTouchedInsideFrame)||
|[onTouch](#onTouch)||
|[hitTest](#hitTest)||
|[isContentsArea](#isContentsArea)||
|[isTouchOkEnabled](#isTouchOkEnabled)||
|[isOkEnabled](#isOkEnabled)||
|[isCancelEnabled](#isCancelEnabled)||
|[isOkTriggered](#isOkTriggered)||
|[isCancelTriggered](#isCancelTriggered)||
|[processOk](#processOk)||
|[playOkSound](#playOkSound)||
|[playBuzzerSound](#playBuzzerSound)||
|[callOkHandler](#callOkHandler)||
|[processCancel](#processCancel)||
|[callCancelHandler](#callCancelHandler)||
|[processPageup](#processPageup)||
|[processPagedown](#processPagedown)||
|[updateInputData](#updateInputData)||
|[updateCursor](#updateCursor)||
|[isCursorVisible](#isCursorVisible)||
|[ensureCursorVisible](#ensureCursorVisible)||
|[callUpdateHelp](#callUpdateHelp)||
|[updateHelp](#updateHelp)||
|[setHelpWindowItem](#setHelpWindowItem)||
|[isCurrentItemEnabled](#isCurrentItemEnabled)||
|[drawAllItems](#drawAllItems)||
|[drawItem](#drawItem)||
|[clearItem](#clearItem)||
|[redrawItem](#redrawItem)||
|[redrawCurrentItem](#redrawCurrentItem)||
|[refresh](#refresh)||

