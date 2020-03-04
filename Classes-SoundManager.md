# SoundManager クラス

[[クラス一覧](Classes)]

(ver.1.6.2)

データベースで定義されたシステム効果音を管理 (データベース - システム - 効果音)

定義場所: [rpg_managers.js](Classes#rpg_managersjs)

**クラスの属性**
- Static クラス

**関連項目**
- [System.json](Json-System.json)

## メソッド

|名前|説明|
|-|-|
|[preloadImportantSounds](#preloadImportantSounds)|主要なシステム効果音をプリロードする|
|[loadSystemSound](#loadSystemSound)|システム効果音をロードする|
|[playSystemSound](#playSystemSound)|システム効果音を再生する|
|[playCursor](#playCursor)|システム効果音 0 を再生する (カーソル)|
|[playOk](#playOk)|システム効果音 1 を再生する (決定)|
|[playCancel](#playCancel)|システム効果音 2 を再生する (キャンセル)|
|[playBuzzer](#playBuzzer)|システム効果音 3 を再生する (ブザー)|
|[playEquip](#playEquip)|システム効果音 4 を再生する (装備)|
|[playSave](#playSave)|システム効果音 5 を再生する (セーブ)|
|[playLoad](#playLoad)|システム効果音 6 を再生する (ロード)|
|[playBattleStart](#playBattleStart)|システム効果音 7 を再生する (戦闘開始)|
|[playEscape](#playEscape)|システム効果音 8 を再生する (逃走)|
|[playEnemyAttack](#playEnemyAttack)|システム効果音 9 を再生する (敵攻撃)|
|[playEnemyDamage](#playEnemyDamage)|システム効果音 10 を再生する (敵ダメージ)|
|[playEnemyCollapse](#playEnemyCollapse)|システム効果音 11 を再生する (敵消滅)|
|[playBossCollapse1](#playBossCollapse1)|システム効果音 12 を再生する (ボス消滅1)|
|[playBossCollapse2](#playBossCollapse2)|システム効果音 13 を再生する (ボス消滅2)|
|[playActorDamage](#playActorDamage)|システム効果音 14 を再生する (味方ダメージ)|
|[playActorCollapse](#playActorCollapse)|システム効果音 15 を再生する (味方戦闘不能)|
|[playRecovery](#playRecovery)|システム効果音 16 を再生する (回復)|
|[playMiss](#playMiss)|システム効果音 17 を再生する (ミス)|
|[playEvasion](#playEvasion)|システム効果音 18 を再生する (回避)|
|[playMagicEvasion](#playMagicEvasion)|システム効果音 19 を再生する (魔法回避)|
|[playReflection](#playReflection)|システム効果音 20 を再生する (魔法反射)|
|[playShop](#playShop)|システム効果音 21 を再生する (ショップ)|
|[playUseItem](#playUseItem)|システム効果音 22 を再生する (アイテム使用)|
|[playUseSkill](#playUseSkill)|システム効果音 23 を再生する (スキル使用)|

***

### preloadImportantSounds

定義: preloadImportantSounds()

主要なシステム効果音をプリロードする

- loadSystemSound() を呼び出し、 0 から 3 番の効果音を読み込む
- [Scene_Boot](Classes-Scene_Boot).start() で呼び出される

***

### loadSystemSound

定義: loadSystemSound(n)

システム効果音をロードする

- [System.json](Json-System.json) の sounds 配列から効果音の設定を読み込む

|引数|型|説明|
|-|-|-|
|n|number|sounds 配列のインデックス|

***

### playSystemSound

定義: playSystemSound(n)

システム効果音を再生する

- [System.json](Json-System.json) の sounds 配列から効果音の設定を読み込む

|引数|型|説明|
|-|-|-|
|n|number|sounds 配列のインデックス|

***

### playCursor

定義: playCursor()

システム効果音 0 を再生する

***

### playOk

定義: playOk()

システム効果音 1 を再生する

***

### playCancel

定義: playCancel()

システム効果音 2 を再生する

***

### playBuzzer

定義: playBuzzer()

システム効果音 3 を再生する

***

### playEquip

定義: playEquip()

システム効果音 4 を再生する

***

### playSave

定義: playSave()

システム効果音 5 を再生する

***

### playLoad

定義: playLoad()

システム効果音 6 を再生する

***

### playBattleStart

定義: playBattleStart()

システム効果音 7 を再生する

***

### playEscape

定義: playEscape()

システム効果音 8 を再生する

***

### playEnemyAttack

定義: playEnemyAttack()

システム効果音 9 を再生する

***

### playEnemyDamage

定義: playEnemyDamage()

システム効果音 10 を再生する

***

### playEnemyCollapse

定義: playEnemyCollapse()

システム効果音 11 を再生する

***

### playBossCollapse1

定義: playBossCollapse1()

システム効果音 12 を再生する

***

### playBossCollapse2

定義: playBossCollapse2()

システム効果音 13 を再生する

***

### playActorDamage

定義: playActorDamage()

システム効果音 14 を再生する

***

### playActorCollapse

定義: playActorCollapse()

システム効果音 15 を再生する

***

### playRecovery

定義: playRecovery()

システム効果音 16 を再生する

***

### playMiss

定義: playMiss()

システム効果音 17 を再生する

***

### playEvasion

定義: playEvasion()

システム効果音 18 を再生する

***

### playMagicEvasion

定義: playMagicEvasion()

システム効果音 19 を再生する

***

### playReflection

定義: playReflection()

システム効果音 20 を再生する

***

### playShop

定義: playShop()

システム効果音 21 を再生する

***

### playUseItem

定義: playUseItem()

システム効果音 22 を再生する

***

### playUseSkill

定義: playUseSkill()

システム効果音 23 を再生する

