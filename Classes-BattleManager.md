# BattleManager クラス

(ver.1.6.2)

戦闘シーンの管理

定義場所: [rpg_managers.js](Classes#rpg_managersjs)

**クラスの属性**
- Static クラス


## メソッド

|名前|説明|
|-|-|
|[setup](#setup)||
|[initMembers](#initMembers)||
|[isBattleTest](#isBattleTest)||
|[setBattleTest](#setBattleTest)||
|[setEventCallback](#setEventCallback)||
|[setLogWindow](#setLogWindow)||
|[setStatusWindow](#setStatusWindow)||
|[setSpriteset](#setSpriteset)||
|[onEncounter](#onEncounter)||
|[ratePreemptive](#ratePreemptive)||
|[rateSurprise](#rateSurprise)||
|[saveBgmAndBgs](#saveBgmAndBgs)||
|[playBattleBgm](#playBattleBgm)||
|[playVictoryMe](#playVictoryMe)||
|[playDefeatMe](#playDefeatMe)||
|[replayBgmAndBgs](#replayBgmAndBgs)||
|[makeEscapeRatio](#makeEscapeRatio)||
|[update](#update)||
|[updateEvent](#updateEvent)||
|[updateEventMain](#updateEventMain)||
|[isBusy](#isBusy)||
|[isInputting](#isInputting)||
|[isInTurn](#isInTurn)||
|[isTurnEnd](#isTurnEnd)||
|[isAborting](#isAborting)||
|[isBattleEnd](#isBattleEnd)||
|[canEscape](#canEscape)||
|[canLose](#canLose)||
|[isEscaped](#isEscaped)||
|[actor](#actor)||
|[clearActor](#clearActor)||
|[changeActor](#changeActor)||
|[startBattle](#startBattle)||
|[displayStartMessages](#displayStartMessages)||
|[startInput](#startInput)||
|[inputtingAction](#inputtingAction)||
|[selectNextCommand](#selectNextCommand)||
|[selectPreviousCommand](#selectPreviousCommand)||
|[refreshStatus](#refreshStatus)||
|[startTurn](#startTurn)||
|[updateTurn](#updateTurn)||
|[processTurn](#processTurn)||
|[endTurn](#endTurn)||
|[isForcedTurn](#isForcedTurn)||
|[updateTurnEnd](#updateTurnEnd)||
|[getNextSubject](#getNextSubject)||
|[allBattleMembers](#allBattleMembers)||
|[makeActionOrders](#makeActionOrders)||
|[startAction](#startAction)||
|[updateAction](#updateAction)||
|[endAction](#endAction)||
|[invokeAction](#invokeAction)||
|[invokeNormalAction](#invokeNormalAction)||
|[invokeCounterAttack](#invokeCounterAttack)||
|[invokeMagicReflection](#invokeMagicReflection)||
|[applySubstitute](#applySubstitute)||
|[checkSubstitute](#checkSubstitute)||
|[isActionForced](#isActionForced)||
|[forceAction](#forceAction)||
|[processForcedAction](#processForcedAction)||
|[abort](#abort)||
|[checkBattleEnd](#checkBattleEnd)||
|[checkAbort](#checkAbort)||
|[processVictory](#processVictory)||
|[processEscape](#processEscape)||
|[processAbort](#processAbort)||
|[processDefeat](#processDefeat)||
|[endBattle](#endBattle)||
|[updateBattleEnd](#updateBattleEnd)||
|[makeRewards](#makeRewards)||
|[displayVictoryMessage](#displayVictoryMessage)||
|[displayDefeatMessage](#displayDefeatMessage)||
|[displayEscapeSuccessMessage](#displayEscapeSuccessMessage)||
|[displayEscapeFailureMessage](#displayEscapeFailureMessage)||
|[displayRewards](#displayRewards)||
|[displayExp](#displayExp)||
|[displayGold](#displayGold)||
|[displayDropItems](#displayDropItems)||
|[gainRewards](#gainRewards)||
|[gainExp](#gainExp)||
|[gainGold](#gainGold)||
|[gainDropItems](#gainDropItems)||


