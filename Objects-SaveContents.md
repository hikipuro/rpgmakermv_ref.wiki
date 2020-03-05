# SaveContents

[[オブジェクト一覧](Objects)]

セーブデータの内容

## SaveContents の構造

```js
{
  "system": {},
  "screen": {},
  "timer": {},
  "switches": {},
  "variables": {},
  "selfSwitches": {},
  "actors": {},
  "party": {},
  "map": {},
  "player": {}
}
```

|名前         |型                                            |説明|
|------------|----------------------------------------------|-|
|system      |[Game_System](Classes-Game_System)            ||
|screen      |[Game_Screen](Classes-Game_Screen)            ||
|timer       |[Game_Timer](Classes-Game_Timer)              ||
|switches    |[Game_Switches](Classes-Game_Switches)        ||
|variables   |[Game_Variables](Classes-Game_Variables)      ||
|selfSwitches|[Game_SelfSwitches](Classes-Game_SelfSwitches)||
|actors      |[Game_Actors](Classes-Game_Actors)            ||
|party       |[Game_Party](Classes-Game_Party)              ||
|map         |[Game_Map](Classes-Game_Map)                  ||
|player      |[Game_Player](Classes-Game_Player)            ||

[$gameTemp](Classes-Game_Temp), 
[$gameMessage](Classes-Game_Message), 
[$gameTroop](Classes-Game_Troop) 
の内容は保存されない

**関連項目**
- [DataManager](Classes-DataManager)
- [file0.rpgsave](Json-file0.rpgsave)
