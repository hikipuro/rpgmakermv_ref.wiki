# グローバル変数一覧

(ver.1.6.2)

RPGツクールMVでは、次のグローバル変数が定義されています。

- 初期値: null
- 定義場所: rpg_managers.js 14行目から

|変数名            |型                                            |説明|
|-----------------|----------------------------------------------|---|
|$dataActors      |[Actors.json](Json-Actors.json)               |※1|
|$dataClasses     |[Classes.json](Json-Classes.json)             |※1|
|$dataSkills      |[Skills.json](Json-Skills.json)               |※1|
|$dataItems       |[Items.json](Json-Items.json)                 |※1|
|$dataWeapons     |[Weapons.json](Json-Weapons.json)             |※1|
|$dataArmors      |[Armors.json](Json-Armors.json)               |※1|
|$dataEnemies     |[Enemies.json](Json-Enemies.json)             |※1|
|$dataTroops      |[Troops.json](Json-Troops.json)               |※1|
|$dataStates      |[States.json](Json-States.json)               |※1|
|$dataAnimations  |[Animations.json](Json-Animations.json)       |※1|
|$dataTilesets    |[Tilesets.json](Json-Tilesets.json)           |※1|
|$dataCommonEvents|[CommonEvents.json](Json-CommonEvents.json)   |※1|
|$dataSystem      |[System.json](Json-System.json)               |※1|
|$dataMapInfos    |[MapInfos.json](Json-MapInfos.json)           |※1|
|$dataMap         |[Map000.json](Json-Map000.json)               |※2|
|$gameTemp        |[Game_Temp](Classes-Game_Temp)                |※3|
|$gameSystem      |[Game_System](Classes-Game_System)            |※3|
|$gameScreen      |[Game_Screen](Classes-Game_Screen)            |※3|
|$gameTimer       |[Game_Timer](Classes-Game_Timer)              |※3|
|$gameMessage     |[Game_Message](Classes-Game_Message)          |※3|
|$gameSwitches    |[Game_Switches](Classes-Game_Switches)        |※3|
|$gameVariables   |[Game_Variables](Classes-Game_Variables)      |※3|
|$gameSelfSwitches|[Game_SelfSwitches](Classes-Game_SelfSwitches)|※3|
|$gameActors      |[Game_Actors](Classes-Game_Actors)            |※3|
|$gameParty       |[Game_Party](Classes-Game_Party)              |※3|
|$gameTroop       |[Game_Troop](Classes-Game_Troop)              |※3|
|$gameMap         |[Game_Map](Classes-Game_Map)                  |※3|
|$gamePlayer      |[Game_Player](Classes-Game_Player)            |※3|
|$testEvent       |[Event.json](Json-Event.json)                 |※1 Event.json もしくは Test_Event.json|
|$plugins         |[$plugins](Json-Plugins)                      |プラグインの設定内容|

- ※1: DataManager.loadDatabase()で初期化される項目
- ※2: DataManager.loadMapData()で初期化される項目
- ※3: DataManager.createGameObjects()で初期化される項目
