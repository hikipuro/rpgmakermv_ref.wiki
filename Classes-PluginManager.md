# PluginManager クラス

(ver.1.6.2)

プラグインの管理

定義場所: [rpg_managers.js](Classes#rpg_managersjs)

**クラスの属性**
- Static クラス

## フィールド

|名前|型|初期値|説明|
|-|-|-|-|
|_path|string|"js/plugins/"|(Static) |
|_scripts|Array.\<string\>|[]|(Static) |
|_errorUrls|Array|[]|(Static) |
|_parameters|object|{}|(Static) |

## メソッド

|名前|説明|
|-|-|
|[setup](#setup)||
|[checkErrors](#checkErrors)||
|[parameters](#parameters)||
|[setParameters](#setParameters)||
|[loadScript](#loadScript)||
|[onError](#onError)||

***

### setup

定義: setup(plugins)

プラグインのロードと設定

|引数|型|説明|
|-|-|-|
|plugins|Array.\<object\>|プラグインの設定内容|

***

### checkErrors

定義: checkErrors()

***

### parameters

定義: parameters(name)

***

### setParameters

定義: setParameters(name, parameters)

***

### loadScript

定義: loadScript(name)

***

### onError

定義: onError(e)

