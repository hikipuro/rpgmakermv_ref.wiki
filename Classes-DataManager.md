# DataManager クラス

(ver.1.6.2)

定義場所: [rpg_managers.js](Classes#rpg_managersjs)

**クラスの属性**
- Static クラス

## フィールド

|名前|型|初期値|説明|
|-|-|-|-|
|_globalId|string|"RPGMV"|(Static) |
|_lastAccessedId|number|1|(Static) |
|_errorUrl|string|null|(Static) |
|_databaseFiles|Array.\<object\>|※1|(Static) |

※1
```js
[
  { name: '$dataActors',       src: 'Actors.json'       },
  { name: '$dataClasses',      src: 'Classes.json'      },
  { name: '$dataSkills',       src: 'Skills.json'       },
  { name: '$dataItems',        src: 'Items.json'        },
  { name: '$dataWeapons',      src: 'Weapons.json'      },
  { name: '$dataArmors',       src: 'Armors.json'       },
  { name: '$dataEnemies',      src: 'Enemies.json'      },
  { name: '$dataTroops',       src: 'Troops.json'       },
  { name: '$dataStates',       src: 'States.json'       },
  { name: '$dataAnimations',   src: 'Animations.json'   },
  { name: '$dataTilesets',     src: 'Tilesets.json'     },
  { name: '$dataCommonEvents', src: 'CommonEvents.json' },
  { name: '$dataSystem',       src: 'System.json'       },
  { name: '$dataMapInfos',     src: 'MapInfos.json'     }
]
```

## メソッド

|名前|説明|
|-|-|
|[loadDatabase](#loadDatabase)||
|[loadDataFile](#loadDataFile)||
|[isDatabaseLoaded](#isDatabaseLoaded)||
|[loadMapData](#loadMapData)||
|[makeEmptyMap](#makeEmptyMap)||
|[isMapLoaded](#isMapLoaded)||
|[onLoad](#onLoad)||
|[extractMetadata](#extractMetadata)||
|[checkError](#checkError)||
|[isBattleTest](#isBattleTest)||
|[isEventTest](#isEventTest)||
|[isSkill](#isSkill)||
|[isItem](#isItem)||
|[isWeapon](#isWeapon)||
|[isArmor](#isArmor)||
|[createGameObjects](#createGameObjects)||
|[setupNewGame](#setupNewGame)||
|[setupBattleTest](#setupBattleTest)||
|[setupEventTest](#setupEventTest)||
|[loadGlobalInfo](#loadGlobalInfo)||
|[saveGlobalInfo](#saveGlobalInfo)||
|[isThisGameFile](#isThisGameFile)||
|[isAnySavefileExists](#isAnySavefileExists)||
|[latestSavefileId](#latestSavefileId)||
|[loadAllSavefileImages](#loadAllSavefileImages)||
|[loadSavefileImages](#loadSavefileImages)||
|[maxSavefiles](#maxSavefiles)||
|[saveGame](#saveGame)||
|[loadGame](#loadGame)||
|[loadSavefileInfo](#loadSavefileInfo)||
|[lastAccessedSavefileId](#lastAccessedSavefileId)||
|[saveGameWithoutRescue](#saveGameWithoutRescue)||
|[loadGameWithoutRescue](#loadGameWithoutRescue)||
|[selectSavefileForNewGame](#selectSavefileForNewGame)||
|[makeSavefileInfo](#makeSavefileInfo)||
|[makeSaveContents](#makeSaveContents)||
|[extractSaveContents](#extractSaveContents)||

***

### loadDatabase

定義: loadDatabase()

***

### loadDataFile

定義: loadDataFile()

***

### isDatabaseLoaded

定義: isDatabaseLoaded()

***

### loadMapData

定義: loadMapData()

***

### makeEmptyMap

定義: makeEmptyMap()

***

### isMapLoaded

定義: isMapLoaded()

***

### onLoad

定義: onLoad()

***

### extractMetadata

定義: extractMetadata()

***

### checkError

定義: checkError()

***

### isBattleTest

定義: isBattleTest()

***

### isEventTest

定義: isEventTest()

***

### isSkill

定義: isSkill()

***

### isItem

定義: isItem()

***

### isWeapon

定義: isWeapon()

***

### isArmor

定義: isArmor()

***

### createGameObjects

定義: createGameObjects()

***

### setupNewGame

定義: setupNewGame()

***

### setupBattleTest

定義: setupBattleTest()

***

### setupEventTest

定義: setupEventTest()

***

### loadGlobalInfo

定義: loadGlobalInfo()

***

### saveGlobalInfo

定義: saveGlobalInfo()

***

### isThisGameFile

定義: isThisGameFile()

***

### isAnySavefileExists

定義: isAnySavefileExists()

***

### latestSavefileId

定義: latestSavefileId()

***

### loadAllSavefileImages

定義: loadAllSavefileImages()

***

### loadSavefileImages

定義: loadSavefileImages()

***

### maxSavefiles

定義: maxSavefiles()

***

### saveGame

定義: saveGame()

***

### loadGame

定義: loadGame()

***

### loadSavefileInfo

定義: loadSavefileInfo()

***

### lastAccessedSavefileId

定義: lastAccessedSavefileId()

***

### saveGameWithoutRescue

定義: saveGameWithoutRescue()

***

### loadGameWithoutRescue

定義: loadGameWithoutRescue()

***

### selectSavefileForNewGame

定義: selectSavefileForNewGame()

***

### makeSavefileInfo

定義: makeSavefileInfo()

***

### makeSaveContents

定義: makeSaveContents()

***

### extractSaveContents

定義: extractSaveContents()

