# Game_Player クラス

[[クラス一覧](Classes) / [rpg_objects.js](Classes#rpg_objectsjs)]

(ver.1.6.2)

プレーヤーの処理を行う

- グローバル変数の $gamePlayer からインスタンスにアクセスする

定義場所: [rpg_objects.js](Classes#rpg_objectsjs)

**クラスの属性**
- 継承元: [Game_Character](Classes-Game_Character)

**関連項目**
- [グローバル変数一覧](GlobalVariables)
- [Game_Followers](Classes-Game_Followers)


## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[initMembers](#initMembers)||
|[clearTransferInfo](#clearTransferInfo)||
|[followers](#followers)||
|[refresh](#refresh)||
|[isStopping](#isStopping)||
|[reserveTransfer](#reserveTransfer)||
|[requestMapReload](#requestMapReload)||
|[isTransferring](#isTransferring)||
|[newMapId](#newMapId)||
|[fadeType](#fadeType)||
|[performTransfer](#performTransfer)||
|[isMapPassable](#isMapPassable)||
|[vehicle](#vehicle)||
|[isInBoat](#isInBoat)||
|[isInShip](#isInShip)||
|[isInAirship](#isInAirship)||
|[isInVehicle](#isInVehicle)||
|[isNormal](#isNormal)||
|[isDashing](#isDashing)||
|[isDebugThrough](#isDebugThrough)||
|[isCollided](#isCollided)||
|[centerX](#centerX)||
|[centerY](#centerY)||
|[center](#center)||
|[locate](#locate)||
|[increaseSteps](#increaseSteps)||
|[makeEncounterCount](#makeEncounterCount)||
|[makeEncounterTroopId](#makeEncounterTroopId)||
|[meetsEncounterConditions](#meetsEncounterConditions)||
|[executeEncounter](#executeEncounter)||
|[startMapEvent](#startMapEvent)||
|[moveByInput](#moveByInput)||
|[canMove](#canMove)||
|[getInputDirection](#getInputDirection)||
|[executeMove](#executeMove)||
|[update](#update)||
|[updateDashing](#updateDashing)||
|[isDashButtonPressed](#isDashButtonPressed)||
|[updateScroll](#updateScroll)||
|[updateVehicle](#updateVehicle)||
|[updateVehicleGetOn](#updateVehicleGetOn)||
|[updateVehicleGetOff](#updateVehicleGetOff)||
|[updateNonmoving](#updateNonmoving)||
|[triggerAction](#triggerAction)||
|[triggerButtonAction](#triggerButtonAction)||
|[triggerTouchAction](#triggerTouchAction)||
|[triggerTouchActionD1](#triggerTouchActionD1)||
|[triggerTouchActionD2](#triggerTouchActionD2)||
|[triggerTouchActionD3](#triggerTouchActionD3)||
|[updateEncounterCount](#updateEncounterCount)||
|[canEncounter](#canEncounter)||
|[encounterProgressValue](#encounterProgressValue)||
|[checkEventTriggerHere](#checkEventTriggerHere)||
|[checkEventTriggerThere](#checkEventTriggerThere)||
|[checkEventTriggerTouch](#checkEventTriggerTouch)||
|[canStartLocalEvents](#canStartLocalEvents)||
|[getOnOffVehicle](#getOnOffVehicle)||
|[getOnVehicle](#getOnVehicle)||
|[getOffVehicle](#getOffVehicle)||
|[forceMoveForward](#forceMoveForward)||
|[isOnDamageFloor](#isOnDamageFloor)||
|[moveStraight](#moveStraight)||
|[moveDiagonally](#moveDiagonally)||
|[jump](#jump)||
|[showFollowers](#showFollowers)||
|[hideFollowers](#hideFollowers)||
|[gatherFollowers](#gatherFollowers)||
|[areFollowersGathering](#areFollowersGathering)||
|[areFollowersGathered](#areFollowersGathered)||
