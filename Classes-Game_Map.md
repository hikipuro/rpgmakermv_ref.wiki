# Game_Map クラス

[[クラス一覧](Classes) / [rpg_objects.js](Classes#rpg_objectsjs)]

(ver.1.6.2)

マップ、マップのスクロールと経路探索を扱う

- グローバル変数の $gameMap からインスタンスにアクセスする

定義場所: [rpg_objects.js](Classes#rpg_objectsjs)

**関連項目**
- [グローバル変数一覧](GlobalVariables)
- [Game_CommonEvent](Classes-Game_CommonEvent)
- [Game_Vehicle](Classes-Game_Vehicle)
- [Game_Event](Classes-Game_Event)
- [Game_Interpreter](Classes-Game_Interpreter)


## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[setup](#setup)||
|[isEventRunning](#isEventRunning)||
|[tileWidth](#tileWidth)||
|[tileHeight](#tileHeight)||
|[mapId](#mapId)||
|[tilesetId](#tilesetId)||
|[displayX](#displayX)||
|[displayY](#displayY)||
|[parallaxName](#parallaxName)||
|[battleback1Name](#battleback1Name)||
|[battleback2Name](#battleback2Name)||
|[requestRefresh](#requestRefresh)||
|[isNameDisplayEnabled](#isNameDisplayEnabled)||
|[disableNameDisplay](#disableNameDisplay)||
|[enableNameDisplay](#enableNameDisplay)||
|[createVehicles](#createVehicles)||
|[refereshVehicles](#refereshVehicles)||
|[vehicles](#vehicles)||
|[vehicle](#vehicle)||
|[boat](#boat)||
|[ship](#ship)||
|[airship](#airship)||
|[setupEvents](#setupEvents)||
|[events](#events)||
|[event](#event)||
|[eraseEvent](#eraseEvent)||
|[parallelCommonEvents](#parallelCommonEvents)||
|[setupScroll](#setupScroll)||
|[setupParallax](#setupParallax)||
|[setupBattleback](#setupBattleback)||
|[setDisplayPos](#setDisplayPos)||
|[parallaxOx](#parallaxOx)||
|[parallaxOy](#parallaxOy)||
|[tileset](#tileset)||
|[tilesetFlags](#tilesetFlags)||
|[displayName](#displayName)||
|[width](#width)||
|[height](#height)||
|[data](#data)||
|[isLoopHorizontal](#isLoopHorizontal)||
|[isLoopVertical](#isLoopVertical)||
|[isDashDisabled](#isDashDisabled)||
|[encounterList](#encounterList)||
|[encounterStep](#encounterStep)||
|[isOverworld](#isOverworld)||
|[screenTileX](#screenTileX)||
|[screenTileY](#screenTileY)||
|[adjustX](#adjustX)||
|[adjustY](#adjustY)||
|[roundX](#roundX)||
|[roundY](#roundY)||
|[xWithDirection](#xWithDirection)||
|[yWithDirection](#yWithDirection)||
|[roundXWithDirection](#roundXWithDirection)||
|[roundYWithDirection](#roundYWithDirection)||
|[deltaX](#deltaX)||
|[deltaY](#deltaY)||
|[distance](#distance)||
|[canvasToMapX](#canvasToMapX)||
|[canvasToMapY](#canvasToMapY)||
|[autoplay](#autoplay)||
|[refreshIfNeeded](#refreshIfNeeded)||
|[refresh](#refresh)||
|[refreshTileEvents](#refreshTileEvents)||
|[eventsXy](#eventsXy)||
|[eventsXyNt](#eventsXyNt)||
|[tileEventsXy](#tileEventsXy)||
|[eventIdXy](#eventIdXy)||
|[scrollDown](#scrollDown)||
|[scrollLeft](#scrollLeft)||
|[scrollRight](#scrollRight)||
|[scrollUp](#scrollUp)||
|[isValid](#isValid)||
|[checkPassage](#checkPassage)||
|[tileId](#tileId)||
|[layeredTiles](#layeredTiles)||
|[allTiles](#allTiles)||
|[autotileType](#autotileType)||
|[isPassable](#isPassable)||
|[isBoatPassable](#isBoatPassable)||
|[isShipPassable](#isShipPassable)||
|[isAirshipLandOk](#isAirshipLandOk)||
|[checkLayeredTilesFlags](#checkLayeredTilesFlags)||
|[isLadder](#isLadder)||
|[isBush](#isBush)||
|[isCounter](#isCounter)||
|[isDamageFloor](#isDamageFloor)||
|[terrainTag](#terrainTag)||
|[regionId](#regionId)||
|[startScroll](#startScroll)||
|[isScrolling](#isScrolling)||
|[update](#update)||
|[updateScroll](#updateScroll)||
|[scrollDistance](#scrollDistance)||
|[doScroll](#doScroll)||
|[updateEvents](#updateEvents)||
|[updateVehicles](#updateVehicles)||
|[updateParallax](#updateParallax)||
|[changeTileset](#changeTileset)||
|[changeBattleback](#changeBattleback)||
|[changeParallax](#changeParallax)||
|[updateInterpreter](#updateInterpreter)||
|[unlockEvent](#unlockEvent)||
|[setupStartingEvent](#setupStartingEvent)||
|[setupTestEvent](#setupTestEvent)||
|[setupStartingMapEvent](#setupStartingMapEvent)||
|[setupAutorunCommonEvent](#setupAutorunCommonEvent)||
|[isAnyEventStarting](#isAnyEventStarting)||

