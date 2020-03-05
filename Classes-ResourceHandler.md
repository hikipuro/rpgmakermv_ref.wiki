# ResourceHandler クラス

[[クラス一覧](Classes) / [rpg_core.js](Classes#rpg_corejs)]

(ver.1.6.2)

リソースの読み込み用

- リソースの読み込みに失敗した時に、読み込み処理を再実行する

定義場所: [rpg_core.js](Classes#rpg_corejs)

**クラスの属性**
- Static クラス

**関連項目**
- [Bitmap](Classes-Bitmap)
- [Graphics](Classes-Graphics)
- [Input](Classes-Input)
- [WebAudio](Classes-WebAudio)
- [DataManager](Classes-DataManager)

## フィールド

|名前                   |型               |初期値                  |説明|
|----------------------|-----------------|-----------------------|-|
|_reloaders            |Array            |[]                     |(Static) |
|_defaultRetryInterval |Array.\<number\> |[500, 1000, 3000]      |(Static) |

## メソッド

|名前|説明|
|-|-|
|[createLoader](#createLoader)||
|[exists](#exists)||
|[retry](#retry)||

***

### createLoader

定義: createLoader(url, retryMethod, resignMethod, retryInterval)

|引数|型|デフォルト値|説明|
|-|-|-|-|
|url|string||リソースのURL|
|retryMethod|function||再読み込みメソッド|
|resignMethod|function|undefined|(オプション) 読み込みエラー時に実行されるメソッド|
|retryInterval|Array.\<number\>|_defaultRetryInterval|(オプション) 再実行の回数と間隔 (ミリ秒)|

#### 戻り値

(function) リソースの読み込みメソッド

***

### exists

定義: exists()

***

### retry

定義: retry()

