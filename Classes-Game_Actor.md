# Game_Actor クラス

[[クラス一覧](Classes) / [rpg_objects.js](Classes#rpg_objectsjs)]

(ver.1.6.2)

アクターの処理を行う

定義場所: [rpg_objects.js](Classes#rpg_objectsjs)

**クラスの属性**
- 継承元: [Game_Battler](Classes-Game_Battler)


## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[initMembers](#initMembers)||
|[setup](#setup)||
|[actorId](#actorId)||
|[actor](#actor)||
|[name](#name)||
|[setName](#setName)||
|[nickname](#nickname)||
|[setNickname](#setNickname)||
|[profile](#profile)||
|[setProfile](#setProfile)||
|[characterName](#characterName)||
|[characterIndex](#characterIndex)||
|[faceName](#faceName)||
|[faceIndex](#faceIndex)||
|[battlerName](#battlerName)||
|[clearStates](#clearStates)||
|[eraseState](#eraseState)||
|[resetStateCounts](#resetStateCounts)||
|[initImages](#initImages)||
|[expForLevel](#expForLevel)||
|[initExp](#initExp)||
|[currentExp](#currentExp)||
|[currentLevelExp](#currentLevelExp)||
|[nextLevelExp](#nextLevelExp)||
|[nextRequiredExp](#nextRequiredExp)||
|[maxLevel](#maxLevel)||
|[isMaxLevel](#isMaxLevel)||
|[initSkills](#initSkills)||
|[initEquips](#initEquips)||
|[equipSlots](#equipSlots)||
|[equips](#equips)||
|[weapons](#weapons)||
|[armors](#armors)||
|[hasWeapon](#hasWeapon)||
|[hasArmor](#hasArmor)||
|[isEquipChangeOk](#isEquipChangeOk)||
|[changeEquip](#changeEquip)||
|[forceChangeEquip](#forceChangeEquip)||
|[tradeItemWithParty](#tradeItemWithParty)||
|[changeEquipById](#changeEquipById)||
|[isEquipped](#isEquipped)||
|[discardEquip](#discardEquip)||
|[releaseUnequippableItems](#releaseUnequippableItems)||
|[clearEquipments](#clearEquipments)||
|[optimizeEquipments](#optimizeEquipments)||
|[bestEquipItem](#bestEquipItem)||
|[calcEquipItemPerformance](#calcEquipItemPerformance)||
|[isSkillWtypeOk](#isSkillWtypeOk)||
|[isWtypeEquipped](#isWtypeEquipped)||
|[refresh](#refresh)||
|[isActor](#isActor)||
|[friendsUnit](#friendsUnit)||
|[opponentsUnit](#opponentsUnit)||
|[index](#index)||
|[isBattleMember](#isBattleMember)||
|[isFormationChangeOk](#isFormationChangeOk)||
|[currentClass](#currentClass)||
|[isClass](#isClass)||
|[skills](#skills)||
|[usableSkills](#usableSkills)||
|[traitObjects](#traitObjects)||
|[attackElements](#attackElements)||
|[hasNoWeapons](#hasNoWeapons)||
|[bareHandsElementId](#bareHandsElementId)||
|[paramMax](#paramMax)||
|[paramBase](#paramBase)||
|[paramPlus](#paramPlus)||
|[attackAnimationId1](#attackAnimationId1)||
|[attackAnimationId2](#attackAnimationId2)||
|[bareHandsAnimationId](#bareHandsAnimationId)||
|[changeExp](#changeExp)||
|[levelUp](#levelUp)||
|[levelDown](#levelDown)||
|[findNewSkills](#findNewSkills)||
|[displayLevelUp](#displayLevelUp)||
|[gainExp](#gainExp)||
|[finalExpRate](#finalExpRate)||
|[benchMembersExpRate](#benchMembersExpRate)||
|[shouldDisplayLevelUp](#shouldDisplayLevelUp)||
|[changeLevel](#changeLevel)||
|[learnSkill](#learnSkill)||
|[forgetSkill](#forgetSkill)||
|[isLearnedSkill](#isLearnedSkill)||
|[hasSkill](#hasSkill)||
|[changeClass](#changeClass)||
|[setCharacterImage](#setCharacterImage)||
|[setFaceImage](#setFaceImage)||
|[setBattlerImage](#setBattlerImage)||
|[isSpriteVisible](#isSpriteVisible)||
|[startAnimation](#startAnimation)||
|[performActionStart](#performActionStart)||
|[performAction](#performAction)||
|[performActionEnd](#performActionEnd)||
|[performAttack](#performAttack)||
|[performDamage](#performDamage)||
|[performEvasion](#performEvasion)||
|[performMagicEvasion](#performMagicEvasion)||
|[performCounter](#performCounter)||
|[performCollapse](#performCollapse)||
|[performVictory](#performVictory)||
|[performEscape](#performEscape)||
|[makeActionList](#makeActionList)||
|[makeAutoBattleActions](#makeAutoBattleActions)||
|[makeConfusionActions](#makeConfusionActions)||
|[makeActions](#makeActions)||
|[onPlayerWalk](#onPlayerWalk)||
|[updateStateSteps](#updateStateSteps)||
|[showAddedStates](#showAddedStates)||
|[showRemovedStates](#showRemovedStates)||
|[stepsForTurn](#stepsForTurn)||
|[turnEndOnMap](#turnEndOnMap)||
|[checkFloorEffect](#checkFloorEffect)||
|[executeFloorDamage](#executeFloorDamage)||
|[basicFloorDamage](#basicFloorDamage)||
|[maxFloorDamage](#maxFloorDamage)||
|[performMapDamage](#performMapDamage)||
|[clearActions](#clearActions)||
|[inputtingAction](#inputtingAction)||
|[selectNextCommand](#selectNextCommand)||
|[selectPreviousCommand](#selectPreviousCommand)||
|[lastMenuSkill](#lastMenuSkill)||
|[setLastMenuSkill](#setLastMenuSkill)||
|[lastBattleSkill](#lastBattleSkill)||
|[setLastBattleSkill](#setLastBattleSkill)||
|[lastCommandSymbol](#lastCommandSymbol)||
|[setLastCommandSymbol](#setLastCommandSymbol)||
|[testEscape](#testEscape)||
|[meetsUsableItemConditions](#meetsUsableItemConditions)||

