# Window_BattleLog クラス

[[クラス一覧](Classes) / [rpg_windows.js](Classes#rpg_windowsjs)]

(ver.1.6.2)

戦闘画面の状況表示

定義場所: [rpg_windows.js](Classes#rpg_windowsjs)

**クラスの属性**
- 継承元: [Window_Selectable](Classes-Window_Selectable)

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[setSpriteset](#setSpriteset)||
|[windowWidth](#windowWidth)||
|[windowHeight](#windowHeight)||
|[maxLines](#maxLines)||
|[createBackBitmap](#createBackBitmap)||
|[createBackSprite](#createBackSprite)||
|[numLines](#numLines)||
|[messageSpeed](#messageSpeed)||
|[isBusy](#isBusy)||
|[update](#update)||
|[updateWait](#updateWait)||
|[updateWaitCount](#updateWaitCount)||
|[updateWaitMode](#updateWaitMode)||
|[setWaitMode](#setWaitMode)||
|[callNextMethod](#callNextMethod)||
|[isFastForward](#isFastForward)||
|[push](#push)||
|[clear](#clear)||
|[wait](#wait)||
|[waitForEffect](#waitForEffect)||
|[waitForMovement](#waitForMovement)||
|[addText](#addText)||
|[pushBaseLine](#pushBaseLine)||
|[popBaseLine](#popBaseLine)||
|[waitForNewLine](#waitForNewLine)||
|[popupDamage](#popupDamage)||
|[performActionStart](#performActionStart)||
|[performAction](#performAction)||
|[performActionEnd](#performActionEnd)||
|[performDamage](#performDamage)||
|[performMiss](#performMiss)||
|[performRecovery](#performRecovery)||
|[performEvasion](#performEvasion)||
|[performMagicEvasion](#performMagicEvasion)||
|[performCounter](#performCounter)||
|[performReflection](#performReflection)||
|[performSubstitute](#performSubstitute)||
|[performCollapse](#performCollapse)||
|[showAnimation](#showAnimation)||
|[showAttackAnimation](#showAttackAnimation)||
|[showActorAttackAnimation](#showActorAttackAnimation)||
|[showEnemyAttackAnimation](#showEnemyAttackAnimation)||
|[showNormalAnimation](#showNormalAnimation)||
|[animationBaseDelay](#animationBaseDelay)||
|[animationNextDelay](#animationNextDelay)||
|[refresh](#refresh)||
|[drawBackground](#drawBackground)||
|[backRect](#backRect)||
|[backColor](#backColor)||
|[backPaintOpacity](#backPaintOpacity)||
|[drawLineText](#drawLineText)||
|[startTurn](#startTurn)||
|[startAction](#startAction)||
|[endAction](#endAction)||
|[displayCurrentState](#displayCurrentState)||
|[displayRegeneration](#displayRegeneration)||
|[displayAction](#displayAction)||
|[displayCounter](#displayCounter)||
|[displayReflection](#displayReflection)||
|[displaySubstitute](#displaySubstitute)||
|[displayActionResults](#displayActionResults)||
|[displayFailure](#displayFailure)||
|[displayCritical](#displayCritical)||
|[displayDamage](#displayDamage)||
|[displayMiss](#displayMiss)||
|[displayEvasion](#displayEvasion)||
|[displayHpDamage](#displayHpDamage)||
|[displayMpDamage](#displayMpDamage)||
|[displayTpDamage](#displayTpDamage)||
|[displayAffectedStatus](#displayAffectedStatus)||
|[displayAutoAffectedStatus](#displayAutoAffectedStatus)||
|[displayChangedStates](#displayChangedStates)||
|[displayAddedStates](#displayAddedStates)||
|[displayRemovedStates](#displayRemovedStates)||
|[displayChangedBuffs](#displayChangedBuffs)||
|[displayBuffs](#displayBuffs)||
|[makeHpDamageText](#makeHpDamageText)||
|[makeMpDamageText](#makeMpDamageText)||
|[makeTpDamageText](#makeTpDamageText)||

