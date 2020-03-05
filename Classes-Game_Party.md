# Game_Party クラス

[[クラス一覧](Classes) / [rpg_objects.js](Classes#rpg_objectsjs)]

(ver.1.6.2)

パーティと、パーティのゴールドとアイテムを扱う

- グローバル変数の $gameParty からインスタンスにアクセスする

定義場所: [rpg_objects.js](Classes#rpg_objectsjs)

**クラスの属性**
- 継承元: [Game_Unit](Classes-Game_Unit)

**関連項目**
- [グローバル変数一覧](GlobalVariables)


## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[initAllItems](#initAllItems)||
|[exists](#exists)||
|[size](#size)||
|[isEmpty](#isEmpty)||
|[members](#members)||
|[allMembers](#allMembers)||
|[battleMembers](#battleMembers)||
|[maxBattleMembers](#maxBattleMembers)||
|[leader](#leader)||
|[reviveBattleMembers](#reviveBattleMembers)||
|[items](#items)||
|[weapons](#weapons)||
|[armors](#armors)||
|[equipItems](#equipItems)||
|[allItems](#allItems)||
|[itemContainer](#itemContainer)||
|[setupStartingMembers](#setupStartingMembers)||
|[name](#name)||
|[setupBattleTest](#setupBattleTest)||
|[setupBattleTestMembers](#setupBattleTestMembers)||
|[setupBattleTestItems](#setupBattleTestItems)||
|[highestLevel](#highestLevel)||
|[addActor](#addActor)||
|[removeActor](#removeActor)||
|[gold](#gold)||
|[gainGold](#gainGold)||
|[loseGold](#loseGold)||
|[maxGold](#maxGold)||
|[steps](#steps)||
|[increaseSteps](#increaseSteps)||
|[numItems](#numItems)||
|[maxItems](#maxItems)||
|[hasMaxItems](#hasMaxItems)||
|[hasItem](#hasItem)||
|[isAnyMemberEquipped](#isAnyMemberEquipped)||
|[gainItem](#gainItem)||
|[discardMembersEquip](#discardMembersEquip)||
|[loseItem](#loseItem)||
|[consumeItem](#consumeItem)||
|[canUse](#canUse)||
|[canInput](#canInput)||
|[isAllDead](#isAllDead)||
|[onPlayerWalk](#onPlayerWalk)||
|[menuActor](#menuActor)||
|[setMenuActor](#setMenuActor)||
|[makeMenuActorNext](#makeMenuActorNext)||
|[makeMenuActorPrevious](#makeMenuActorPrevious)||
|[targetActor](#targetActor)||
|[setTargetActor](#setTargetActor)||
|[lastItem](#lastItem)||
|[setLastItem](#setLastItem)||
|[swapOrder](#swapOrder)||
|[charactersForSavefile](#charactersForSavefile)||
|[facesForSavefile](#facesForSavefile)||
|[partyAbility](#partyAbility)||
|[hasEncounterHalf](#hasEncounterHalf)||
|[hasEncounterNone](#hasEncounterNone)||
|[hasCancelSurprise](#hasCancelSurprise)||
|[hasRaisePreemptive](#hasRaisePreemptive)||
|[hasGoldDouble](#hasGoldDouble)||
|[hasDropItemDouble](#hasDropItemDouble)||
|[ratePreemptive](#ratePreemptive)||
|[rateSurprise](#rateSurprise)||
|[performVictory](#performVictory)||
|[performEscape](#performEscape)||
|[removeBattleStates](#removeBattleStates)||
|[requestMotionRefresh](#requestMotionRefresh)||

