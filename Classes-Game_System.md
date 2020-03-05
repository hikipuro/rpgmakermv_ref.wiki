# Game_System クラス

[[クラス一覧](Classes)]

(ver.1.6.2)

システムデータを扱う

- グローバル変数の $gameSystem からインスタンスにアクセスする

定義場所: [rpg_objects.js](Classes#rpg_objectsjs)

**関連項目**
- [グローバル変数一覧](GlobalVariables)
- [System.json](Json-System.json)


## メソッド

|名前|説明|
|-|-|
|[initialize](#initialize)|初期化|
|[isJapanese](#isJapanese)|ゲームが日本語か確認する|
|[isChinese](#isChinese)|ゲームが中国語か確認する|
|[isKorean](#isKorean)|ゲームが韓国語か確認する|
|[isCJK](#isCJK)|ゲームが日本語、中国語、韓国語のいずれかに当てはまるか確認する|
|[isRussian](#isRussian)|ゲームがロシア語か確認する|
|[isSideView](#isSideView)|サイドビュー戦闘を使用するか確認する|
|[isSaveEnabled](#isSaveEnabled)||
|[disableSave](#disableSave)||
|[enableSave](#enableSave)||
|[isMenuEnabled](#isMenuEnabled)||
|[disableMenu](#disableMenu)||
|[enableMenu](#enableMenu)||
|[isEncounterEnabled](#isEncounterEnabled)||
|[disableEncounter](#disableEncounter)||
|[enableEncounter](#enableEncounter)||
|[isFormationEnabled](#isFormationEnabled)||
|[disableFormation](#disableFormation)||
|[enableFormation](#enableFormation)||
|[battleCount](#battleCount)||
|[winCount](#winCount)||
|[escapeCount](#escapeCount)||
|[saveCount](#saveCount)||
|[versionId](#versionId)||
|[windowTone](#windowTone)||
|[setWindowTone](#setWindowTone)||
|[battleBgm](#battleBgm)||
|[setBattleBgm](#setBattleBgm)||
|[victoryMe](#victoryMe)||
|[setVictoryMe](#setVictoryMe)||
|[defeatMe](#defeatMe)||
|[setDefeatMe](#setDefeatMe)||
|[onBattleStart](#onBattleStart)||
|[onBattleWin](#onBattleWin)||
|[onBattleEscape](#onBattleEscape)||
|[onBeforeSave](#onBeforeSave)||
|[onAfterLoad](#onAfterLoad)||
|[playtime](#playtime)||
|[playtimeText](#playtimeText)||
|[saveBgm](#saveBgm)||
|[replayBgm](#replayBgm)||
|[saveWalkingBgm](#saveWalkingBgm)||
|[replayWalkingBgm](#replayWalkingBgm)||
|[saveWalkingBgm2](#saveWalkingBgm2)||

***

### initialize

定義: initialize()

初期化。コンストラクタから呼び出される

***

### isJapanese

定義: isJapanese()

ゲームが日本語か確認する

- $dataSystem.locale の値を確認する

#### 戻り値

(boolean)

- 日本語: true
- それ以外: false

***

### isChinese

定義: isChinese()

ゲームが中国語か確認する

- $dataSystem.locale の値を確認する

#### 戻り値

(boolean)

- 中国語: true
- それ以外: false

***

### isKorean

定義: isKorean()

ゲームが韓国語か確認する

- $dataSystem.locale の値を確認する

#### 戻り値

(boolean)

- 韓国語: true
- それ以外: false

***

### isCJK

定義: isCJK()

ゲームが日本語、中国語、韓国語のいずれかに当てはまるか確認する

- $dataSystem.locale の値を確認する

#### 戻り値

(boolean)

- 日本語、中国語、韓国語のいずれか: true
- それ以外: false

***

### isRussian

定義: isRussian()

ゲームがロシア語か確認する

- $dataSystem.locale の値を確認する

#### 戻り値

(boolean)

- ロシア語: true
- それ以外: false

***

### isSideView

定義: isSideView()

サイドビュー戦闘を使用するか確認する

#### 戻り値

(boolean)

- サイドビュー: true
- それ以外: false

***

### isSaveEnabled

定義: isSaveEnabled()

***

### disableSave

定義: disableSave()

***

### enableSave

定義: enableSave()

***

### isMenuEnabled

定義: isMenuEnabled()

***

### disableMenu

定義: disableMenu()

***

### enableMenu

定義: enableMenu()

***

### isEncounterEnabled

定義: isEncounterEnabled()

***

### disableEncounter

定義: disableEncounter()

***

### enableEncounter

定義: enableEncounter()

***

### isFormationEnabled

定義: isFormationEnabled()

***

### disableFormation

定義: disableFormation()

***

### enableFormation

定義: enableFormation()

***

### battleCount

定義: battleCount()

***

### winCount

定義: winCount()

***

### escapeCount

定義: escapeCount()

***

### saveCount

定義: saveCount()

***

### versionId

定義: versionId()

***

### windowTone

定義: windowTone()

***

### setWindowTone

定義: setWindowTone()

***

### battleBgm

定義: battleBgm()

***

### setBattleBgm

定義: setBattleBgm()

***

### victoryMe

定義: victoryMe()

***

### setVictoryMe

定義: setVictoryMe()

***

### defeatMe

定義: defeatMe()

***

### setDefeatMe

定義: setDefeatMe()

***

### onBattleStart

定義: onBattleStart()

***

### onBattleWin

定義: onBattleWin()

***

### onBattleEscape

定義: onBattleEscape()

***

### onBeforeSave

定義: onBeforeSave()

***

### onAfterLoad

定義: onAfterLoad()

***

### playtime

定義: playtime()

***

### playtimeText

定義: playtimeText()

***

### saveBgm

定義: saveBgm()

***

### replayBgm

定義: replayBgm()

***

### saveWalkingBgm

定義: saveWalkingBgm()

***

### replayWalkingBgm

定義: replayWalkingBgm()

***

### saveWalkingBgm2

定義: saveWalkingBgm2()

