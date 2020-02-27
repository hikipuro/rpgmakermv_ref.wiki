# SceneManager クラス

(ver.1.6.2)

定義場所: rpg_managers.js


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
|[initInput](#initInput)||
|[initNwjs](#initNwjs)||
|[checkPluginErrors](#checkPluginErrors)||
|[setupErrorHandlers](#setupErrorHandlers)||
|[requestUpdate](#requestUpdate)|毎フレーム再描画する処理を開始する|
|[update](#update)|毎フレーム再描画する処理|
|[terminate](#terminate)||
|[onError](#onError)||
|[onKeyDown](#onKeyDown)||
|[catchException](#catchException)||
|[tickStart](#tickStart)||
|[tickEnd](#tickEnd)||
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
|[exit](#exit)||
|[clearStack](#clearStack)||
|[stop](#stop)||
|[prepareNextScene](#prepareNextScene)||
|[snap](#snap)||
|[snapForBackground](#snapForBackground)||
|[backgroundBitmap](#backgroundBitmap)||
|[resume](#resume)||

***

### run

定義: run(sceneClass)

引数で指定されたシーンを開始する

|引数|型|説明|
|-|-|-|
|sceneClass|Scene_Base|Scene_Base から派生しているクラスの名前|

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

### goto

定義: goto(sceneClass)

現在のシーンを停止し、引数で指定されたシーンを次のシーンとする

_nextScene フィールドに sceneClass 引数のインスタンスがセットされる

|引数|型|説明|
|-|-|-|
|sceneClass|Scene_Base|Scene_Base から派生しているクラスの名前|
