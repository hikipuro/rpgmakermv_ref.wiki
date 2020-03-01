# SceneManager クラス

(ver.1.6.2)

定義場所: [rpg_managers.js](Classes#rpg_managersjs)

**クラスの属性**
- Static クラス

## フィールド

|名前|初期値|説明|
|-|-|-|
|_scene|null||
|_nextScene|null||
|_stack|[]||
|_stopped|false||
|_sceneStarted|false||
|_exiting|false||
|_previousClass|null||
|_backgroundBitmap|null||
|_screenWidth|816||
|_screenHeight|624||
|_boxWidth|816||
|_boxHeight|624||
|_deltaTime|1.0 / 60.0||
|_currentTime|||
|_accumulator|0.0||

## メソッド

|名前|説明|
|-|-|
|[run](#run)|引数で指定されたシーンを開始する|
|[initialize](#initialize)||
|[initGraphics](#initGraphics)||
|[preferableRendererType](#preferableRendererType)||
|[shouldUseCanvasRenderer](#shouldUseCanvasRenderer)||
|[checkWebGL](#checkWebGL)||
|[checkFileAccess](#checkFileAccess)||
|[initAudio](#initAudio)||
|[initInput](#initInput)|キー入力処理を初期化する|
|[initNwjs](#initNwjs)||
|[checkPluginErrors](#checkPluginErrors)||
|[setupErrorHandlers](#setupErrorHandlers)||
|[requestUpdate](#requestUpdate)|毎フレーム再描画する処理を開始する|
|[update](#update)|毎フレーム再描画する処理|
|[terminate](#terminate)||
|[onError](#onError)||
|[onKeyDown](#onKeyDown)||
|[catchException](#catchException)||
|[tickStart](#tickStart)|処理時間の計測を開始|
|[tickEnd](#tickEnd)|処理時間の計測を終了|
|[updateInputData](#updateInputData)||
|[updateMain](#updateMain)||
|[updateManagers](#updateManagers)||
|[changeScene](#changeScene)||
|[updateScene](#updateScene)||
|[renderScene](#renderScene)||
|[onSceneCreate](#onSceneCreate)||
|[onSceneStart](#onSceneStart)||
|[onSceneLoading](#onSceneLoading)||
|[isSceneChanging](#isSceneChanging)||
|[isCurrentSceneBusy](#isCurrentSceneBusy)||
|[isCurrentSceneStarted](#isCurrentSceneStarted)||
|[isNextScene](#isNextScene)||
|[isPreviousScene](#isPreviousScene)||
|[goto](#goto)|現在のシーンを停止し、引数で指定されたシーンを次のシーンとする|
|[push](#push)||
|[pop](#pop)||
|[exit](#exit)|ゲームを終了する|
|[clearStack](#clearStack)||
|[stop](#stop)|ゲームを停止する|
|[prepareNextScene](#prepareNextScene)||
|[snap](#snap)||
|[snapForBackground](#snapForBackground)||
|[backgroundBitmap](#backgroundBitmap)||
|[resume](#resume)|ゲームを再開する|
|[_getTimeInMsWithoutMobileSafari](#_getTimeInMsWithoutMobileSafari)|経過時間をミリ秒で返す|

***

### run

定義: run(sceneClass)

引数で指定されたシーンを開始する

|引数|型|説明|
|-|-|-|
|sceneClass|Scene_Base|Scene_Base から派生しているクラスの名前|

***

### initInput

定義: initInput()

キー入力処理を初期化する

***

### requestUpdate

定義: requestUpdate()

毎フレーム再描画する処理を開始する

_stopped フィールドが false の場合のみ、 requestAnimationFrame(this.update.bind(this)) を呼び出す

***

### update

定義: update()

毎フレーム再描画する処理

***

### tickStart

定義: tickStart()

処理時間の計測を開始

処理時間は FPSMeter (外部ライブラリ) で表示される

***

### tickEnd

定義: tickEnd()

処理時間の計測を終了

処理時間は FPSMeter (外部ライブラリ) で表示される

***

### goto

定義: goto(sceneClass)

現在のシーンを停止し、引数で指定されたシーンを次のシーンとする

_nextScene フィールドに sceneClass 引数のインスタンスがセットされる

|引数|型|説明|
|-|-|-|
|sceneClass|Scene_Base|Scene_Base から派生しているクラスの名前|

***

### exit

定義: exit()

ゲームを終了する

***

### stop

定義: stop()

ゲームを停止する

***

### resume

定義: resume()

ゲームを再開する

***

### _getTimeInMsWithoutMobileSafari

定義: _getTimeInMsWithoutMobileSafari()

経過時間をミリ秒で返す
