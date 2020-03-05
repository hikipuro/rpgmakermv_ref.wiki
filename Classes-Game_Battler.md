# Game_Battler クラス

[[クラス一覧](Classes) / [rpg_objects.js](Classes#rpg_objectsjs)]

(ver.1.6.2)

[Game_Actor](Classes-Game_Actor) と [Game_Enemy](Classes-Game_Enemy) の親クラス。スプライトとアクションを扱う

定義場所: [rpg_objects.js](Classes#rpg_objectsjs)

**クラスの属性**
- 継承元: [Game_BattlerBase](Classes-Game_BattlerBase)

## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)||
|[initMembers](#initMembers)||
|[clearAnimations](#clearAnimations)||
|[clearDamagePopup](#clearDamagePopup)||
|[clearWeaponAnimation](#clearWeaponAnimation)||
|[clearEffect](#clearEffect)||
|[clearMotion](#clearMotion)||
|[requestEffect](#requestEffect)||
|[requestMotion](#requestMotion)||
|[requestMotionRefresh](#requestMotionRefresh)||
|[select](#select)||
|[deselect](#deselect)||
|[isAnimationRequested](#isAnimationRequested)||
|[isDamagePopupRequested](#isDamagePopupRequested)||
|[isEffectRequested](#isEffectRequested)||
|[isMotionRequested](#isMotionRequested)||
|[isWeaponAnimationRequested](#isWeaponAnimationRequested)||
|[isMotionRefreshRequested](#isMotionRefreshRequested)||
|[isSelected](#isSelected)||
|[effectType](#effectType)||
|[motionType](#motionType)||
|[weaponImageId](#weaponImageId)||
|[shiftAnimation](#shiftAnimation)||
|[startAnimation](#startAnimation)||
|[startDamagePopup](#startDamagePopup)||
|[startWeaponAnimation](#startWeaponAnimation)||
|[action](#action)||
|[setAction](#setAction)||
|[numActions](#numActions)||
|[clearActions](#clearActions)||
|[result](#result)||
|[clearResult](#clearResult)||
|[refresh](#refresh)||
|[addState](#addState)||
|[isStateAddable](#isStateAddable)||
|[isStateRestrict](#isStateRestrict)||
|[onRestrict](#onRestrict)||
|[removeState](#removeState)||
|[escape](#escape)||
|[addBuff](#addBuff)||
|[addDebuff](#addDebuff)||
|[removeBuff](#removeBuff)||
|[removeBattleStates](#removeBattleStates)||
|[removeAllBuffs](#removeAllBuffs)||
|[removeStatesAuto](#removeStatesAuto)||
|[removeBuffsAuto](#removeBuffsAuto)||
|[removeStatesByDamage](#removeStatesByDamage)||
|[makeActionTimes](#makeActionTimes)||
|[makeActions](#makeActions)||
|[speed](#speed)||
|[makeSpeed](#makeSpeed)||
|[currentAction](#currentAction)||
|[removeCurrentAction](#removeCurrentAction)||
|[setLastTarget](#setLastTarget)||
|[forceAction](#forceAction)||
|[useItem](#useItem)||
|[consumeItem](#consumeItem)||
|[gainHp](#gainHp)||
|[gainMp](#gainMp)||
|[gainTp](#gainTp)||
|[gainSilentTp](#gainSilentTp)||
|[initTp](#initTp)||
|[clearTp](#clearTp)||
|[chargeTpByDamage](#chargeTpByDamage)||
|[regenerateHp](#regenerateHp)||
|[maxSlipDamage](#maxSlipDamage)||
|[regenerateMp](#regenerateMp)||
|[regenerateTp](#regenerateTp)||
|[regenerateAll](#regenerateAll)||
|[onBattleStart](#onBattleStart)||
|[onAllActionsEnd](#onAllActionsEnd)||
|[onTurnEnd](#onTurnEnd)||
|[onBattleEnd](#onBattleEnd)||
|[onDamage](#onDamage)||
|[setActionState](#setActionState)||
|[isUndecided](#isUndecided)||
|[isInputting](#isInputting)||
|[isWaiting](#isWaiting)||
|[isActing](#isActing)||
|[isChanting](#isChanting)||
|[isGuardWaiting](#isGuardWaiting)||
|[performActionStart](#performActionStart)||
|[performAction](#performAction)||
|[performActionEnd](#performActionEnd)||
|[performDamage](#performDamage)||
|[performMiss](#performMiss)||
|[performRecovery](#performRecovery)||
|[performEvasion](#performEvasion)||
|[performMagicEvasion](#performMagicEvasion)||
|[performCounter](#performCounter)||
|[performReflection](#performReflection)||
|[performSubstitute](#performSubstitute)||
|[performCollapse](#performCollapse)||

