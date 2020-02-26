# グローバル変数一覧

(ver.1.6.2)

RPGツクールMVでは、次のグローバル変数が定義されています。

- 初期値: null
- 定義場所: rpg_managers.js 14行目から

|変数名            |型|説明|
|-----------------|-|-|
|$dataActors      |                 |DataManager.loadDatabase()で初期化 (Actors.json)|
|$dataClasses     |                 |DataManager.loadDatabase()で初期化 (Classes.json)|
|$dataSkills      |                 |DataManager.loadDatabase()で初期化 (Skills.json)|
|$dataItems       |                 |DataManager.loadDatabase()で初期化 (Items.json)|
|$dataWeapons     |                 |DataManager.loadDatabase()で初期化 (Weapons.json)|
|$dataArmors      |                 |DataManager.loadDatabase()で初期化 (Armors.json)|
|$dataEnemies     |                 |DataManager.loadDatabase()で初期化 (Enemies.json)|
|$dataTroops      |                 |DataManager.loadDatabase()で初期化 (Troops.json)|
|$dataStates      |                 |DataManager.loadDatabase()で初期化 (States.json)|
|$dataAnimations  |                 |DataManager.loadDatabase()で初期化 (Animations.json)|
|$dataTilesets    |                 |DataManager.loadDatabase()で初期化 (Tilesets.json)|
|$dataCommonEvents|                 |DataManager.loadDatabase()で初期化 (CommonEvents.json)|
|$dataSystem      |                 |DataManager.loadDatabase()で初期化 (System.json)|
|$dataMapInfos    |                 |DataManager.loadDatabase()で初期化 (MapInfos.json)|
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
|$testEvent       |                 |DataManager.loadDatabase()で初期化 (Event.json もしくは Test_Event.json)|