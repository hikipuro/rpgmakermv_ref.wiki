# Decrypter クラス

[[クラス一覧](Classes)]

(ver.1.6.2)

定義場所: [rpg_core.js](Classes#rpg_corejs)

**クラスの属性**
- Static クラス

## メソッド

|名前|説明|
|-|-|
|[checkImgIgnore](#checkImgIgnore)||
|[decryptImg](#decryptImg)||
|[decryptHTML5Audio](#decryptHTML5Audio)||
|[cutArrayHeader](#cutArrayHeader)||
|[decryptArrayBuffer](#decryptArrayBuffer)||
|[createBlobUrl](#createBlobUrl)||
|[extToEncryptExt](#extToEncryptExt)|ファイル名を暗号化されたファイルの拡張子に置き換える|
|[readEncryptionkey](#readEncryptionkey)||

***

### checkImgIgnore

定義: checkImgIgnore()

***

### decryptImg

定義: decryptImg()

***

### decryptHTML5Audio

定義: decryptHTML5Audio()

***

### cutArrayHeader

定義: cutArrayHeader()

***

### decryptArrayBuffer

定義: decryptArrayBuffer()

***

### createBlobUrl

定義: createBlobUrl()

***

### extToEncryptExt

定義: extToEncryptExt(url)

ファイル名を暗号化されたファイルの拡張子に置き換える

- .ogg: .rpgmvo に置き換え
- .m4a: .rpgmvm に置き換え
- .png: .rpgmvp に置き換え
- それ以外: 置き換え処理を実行しない

|引数|型|説明|
|-|-|-|
|url|string|ファイルのURL|

#### 戻り値

(string) 拡張子が置き換えられたURL

***

### readEncryptionkey

定義: readEncryptionkey()


