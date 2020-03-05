# Game_Event クラス

[[クラス一覧](Classes) / [rpg_objects.js](Classes#rpg_objectsjs)]

(ver.1.6.2)

イベントを扱う (ページスイッチと並列イベントの実行機能を含む)

定義場所: [rpg_objects.js](Classes#rpg_objectsjs)

**クラスの属性**
- 継承元: [Game_Character](Classes-Game_Character)

**関連項目**
- [Game_Map](Classes-Game_Map)
- [Game_Interpreter](Classes-Game_Interpreter)

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[initMembers](#initMembers)||
|[eventId](#eventId)||
|[event](#event)||
|[page](#page)||
|[list](#list)||
|[isCollidedWithCharacters](#isCollidedWithCharacters)||
|[isCollidedWithEvents](#isCollidedWithEvents)||
|[isCollidedWithPlayerCharacters](#isCollidedWithPlayerCharacters)||
|[lock](#lock)||
|[unlock](#unlock)||
|[updateStop](#updateStop)||
|[updateSelfMovement](#updateSelfMovement)||
|[stopCountThreshold](#stopCountThreshold)||
|[moveTypeRandom](#moveTypeRandom)||
|[moveTypeTowardPlayer](#moveTypeTowardPlayer)||
|[isNearThePlayer](#isNearThePlayer)||
|[moveTypeCustom](#moveTypeCustom)||
|[isStarting](#isStarting)||
|[clearStartingFlag](#clearStartingFlag)||
|[isTriggerIn](#isTriggerIn)||
|[start](#start)||
|[erase](#erase)||
|[refresh](#refresh)||
|[findProperPageIndex](#findProperPageIndex)||
|[meetsConditions](#meetsConditions)||
|[setupPage](#setupPage)||
|[clearPageSettings](#clearPageSettings)||
|[setupPageSettings](#setupPageSettings)||
|[isOriginalPattern](#isOriginalPattern)||
|[resetPattern](#resetPattern)||
|[checkEventTriggerTouch](#checkEventTriggerTouch)||
|[checkEventTriggerAuto](#checkEventTriggerAuto)||
|[update](#update)||
|[updateParallel](#updateParallel)||
|[locate](#locate)||
|[forceMoveRoute](#forceMoveRoute)||
