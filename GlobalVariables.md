# グローバル変数一覧

(ver.1.6.2)

RPGツクールMVでは、次のグローバル変数が定義されています。

- 初期値: null
- 定義場所: rpg_managers.js 14行目から

|変数名            |型|説明|
|-----------------|-|-|
|$dataActors      |[Actors.json](Json-Actors.json)||
|$dataClasses     |[Classes.json](Json-Classes.json)||
|$dataSkills      |[Skills.json](Json-Skills.json)||
|$dataItems       |[Items.json](Json-Items.json)||
|$dataWeapons     |[Weapons.json](Json-Weapons.json)||
|$dataArmors      |[Armors.json](Json-Armors.json)||
|$dataEnemies     |[Enemies.json](Json-Enemies.json)||
|$dataTroops      |[Troops.json](Json-Troops.json)||
|$dataStates      |[States.json](Json-States.json)||
|$dataAnimations  |[Animations.json](Json-Animations.json)||
|$dataTilesets    |[Tilesets.json](Json-Tilesets.json)||
|$dataCommonEvents|[CommonEvents.json](Json-CommonEvents.json)||
|$dataSystem      |[System.json](Json-System.json)||
|$dataMapInfos    |[MapInfos.json](Json-MapInfos.json)||
|$dataMap         |                 |DataManager.makeEmptyMap()で初期化|
|$gameTemp        |Game_Temp        |DataManager.createGameObjects()で初期化|
|$gameSystem      |Game_System      |DataManager.createGameObjects()で初期化|
|$gameScreen      |Game_Screen      |DataManager.createGameObjects()で初期化|
|$gameTimer       |Game_Timer       |DataManager.createGameObjects()で初期化|
|$gameMessage     |Game_Message     |DataManager.createGameObjects()で初期化|
|$gameSwitches    |Game_Switches    |DataManager.createGameObjects()で初期化|
|$gameVariables   |Game_Variables   |DataManager.createGameObjects()で初期化|
|$gameSelfSwitches|Game_SelfSwitches|DataManager.createGameObjects()で初期化|
|$gameActors      |Game_Actors      |DataManager.createGameObjects()で初期化|
|$gameParty       |Game_Party       |DataManager.createGameObjects()で初期化|
|$gameTroop       |Game_Troop       |DataManager.createGameObjects()で初期化|
|$gameMap         |Game_Map         |DataManager.createGameObjects()で初期化|
|$gamePlayer      |Game_Player      |DataManager.createGameObjects()で初期化|
|$testEvent       |[Event.json](Json-Event.json)|Event.json もしくは Test_Event.json|

## DataManager.loadDatabase()で初期化される項目

- $dataActors
- $dataClasses
- $dataSkills
- $dataItems
- $dataWeapons
- $dataArmors
- $dataEnemies
- $dataTroops
- $dataStates
- $dataAnimations
- $dataTilesets
- $dataCommonEvents
- $dataSystem
- $dataMapInfos
- $testEvent
