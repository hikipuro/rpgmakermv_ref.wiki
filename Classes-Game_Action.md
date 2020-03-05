# Game_Action クラス

[[クラス一覧](Classes) / [rpg_objects.js](Classes#rpg_objectsjs)]

(ver.1.6.2)

戦闘シーンのアクションを扱う

定義場所: [rpg_objects.js](Classes#rpg_objectsjs)

**関連項目**
- [BattleManager](Classes-BattleManager)
- [Game_Battler](Classes-Game_Battler)
- [Game_Actor](Classes-Game_Actor)
- [Scene_ItemBase](Classes-Scene_ItemBase)
- [Window_MenuActor](Classes-Window_MenuActor)

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[clear](#clear)||
|[setSubject](#setSubject)||
|[subject](#subject)||
|[friendsUnit](#friendsUnit)||
|[opponentsUnit](#opponentsUnit)||
|[setEnemyAction](#setEnemyAction)||
|[setAttack](#setAttack)||
|[setGuard](#setGuard)||
|[setSkill](#setSkill)||
|[setItem](#setItem)||
|[setItemObject](#setItemObject)||
|[setTarget](#setTarget)||
|[item](#item)||
|[isSkill](#isSkill)||
|[isItem](#isItem)||
|[numRepeats](#numRepeats)||
|[checkItemScope](#checkItemScope)||
|[isForOpponent](#isForOpponent)||
|[isForFriend](#isForFriend)||
|[isForDeadFriend](#isForDeadFriend)||
|[isForUser](#isForUser)||
|[isForOne](#isForOne)||
|[isForRandom](#isForRandom)||
|[isForAll](#isForAll)||
|[needsSelection](#needsSelection)||
|[numTargets](#numTargets)||
|[checkDamageType](#checkDamageType)||
|[isHpEffect](#isHpEffect)||
|[isMpEffect](#isMpEffect)||
|[isDamage](#isDamage)||
|[isRecover](#isRecover)||
|[isDrain](#isDrain)||
|[isHpRecover](#isHpRecover)||
|[isMpRecover](#isMpRecover)||
|[isCertainHit](#isCertainHit)||
|[isPhysical](#isPhysical)||
|[isMagical](#isMagical)||
|[isAttack](#isAttack)||
|[isGuard](#isGuard)||
|[isMagicSkill](#isMagicSkill)||
|[decideRandomTarget](#decideRandomTarget)||
|[setConfusion](#setConfusion)||
|[prepare](#prepare)||
|[isValid](#isValid)||
|[speed](#speed)||
|[makeTargets](#makeTargets)||
|[repeatTargets](#repeatTargets)||
|[confusionTarget](#confusionTarget)||
|[targetsForOpponents](#targetsForOpponents)||
|[targetsForFriends](#targetsForFriends)||
|[evaluate](#evaluate)||
|[itemTargetCandidates](#itemTargetCandidates)||
|[evaluateWithTarget](#evaluateWithTarget)||
|[testApply](#testApply)||
|[hasItemAnyValidEffects](#hasItemAnyValidEffects)||
|[testItemEffect](#testItemEffect)||
|[itemCnt](#itemCnt)||
|[itemMrf](#itemMrf)||
|[itemHit](#itemHit)||
|[itemEva](#itemEva)||
|[itemCri](#itemCri)||
|[apply](#apply)||
|[makeDamageValue](#makeDamageValue)||
|[evalDamageFormula](#evalDamageFormula)||
|[calcElementRate](#calcElementRate)||
|[elementsMaxRate](#elementsMaxRate)||
|[applyCritical](#applyCritical)||
|[applyVariance](#applyVariance)||
|[applyGuard](#applyGuard)||
|[executeDamage](#executeDamage)||
|[executeHpDamage](#executeHpDamage)||
|[executeMpDamage](#executeMpDamage)||
|[gainDrainedHp](#gainDrainedHp)||
|[gainDrainedMp](#gainDrainedMp)||
|[applyItemEffect](#applyItemEffect)||
|[itemEffectRecoverHp](#itemEffectRecoverHp)||
|[itemEffectRecoverMp](#itemEffectRecoverMp)||
|[itemEffectGainTp](#itemEffectGainTp)||
|[itemEffectAddState](#itemEffectAddState)||
|[itemEffectAddAttackState](#itemEffectAddAttackState)||
|[itemEffectAddNormalState](#itemEffectAddNormalState)||
|[itemEffectRemoveState](#itemEffectRemoveState)||
|[itemEffectAddBuff](#itemEffectAddBuff)||
|[itemEffectAddDebuff](#itemEffectAddDebuff)||
|[itemEffectRemoveBuff](#itemEffectRemoveBuff)||
|[itemEffectRemoveDebuff](#itemEffectRemoveDebuff)||
|[itemEffectSpecial](#itemEffectSpecial)||
|[itemEffectGrow](#itemEffectGrow)||
|[itemEffectLearnSkill](#itemEffectLearnSkill)||
|[itemEffectCommonEvent](#itemEffectCommonEvent)||
|[makeSuccess](#makeSuccess)||
|[applyItemUserEffect](#applyItemUserEffect)||
|[lukEffectRate](#lukEffectRate)||
|[applyGlobal](#applyGlobal)||

