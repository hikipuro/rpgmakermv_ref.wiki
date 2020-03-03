# StorageManager クラス

(ver.1.6.2)

定義場所: [rpg_managers.js](Classes#rpg_managersjs)

**クラスの属性**
- Static クラス


## メソッド

|名前|説明|
|-|-|
|[save](#save)||
|[load](#load)||
|[exists](#exists)||
|[remove](#remove)||
|[backup](#backup)||
|[backupExists](#backupExists)||
|[cleanBackup](#cleanBackup)||
|[restoreBackup](#restoreBackup)||
|[isLocalMode](#isLocalMode)||
|[saveToLocalFile](#saveToLocalFile)||
|[loadFromLocalFile](#loadFromLocalFile)|ローカルのセーブファイルを読み込む|
|[loadFromLocalBackupFile](#loadFromLocalBackupFile)|ローカルのセーブファイルのバックアップを読み込む|
|[localFileBackupExists](#localFileBackupExists)|ローカルのセーブファイルのバックアップが存在するか確認する|
|[localFileExists](#localFileExists)|ローカルのセーブファイルが存在するか確認する|
|[removeLocalFile](#removeLocalFile)|ローカルのセーブファイルを削除する|
|[saveToWebStorage](#saveToWebStorage)|WebStorage にセーブファイルを保存する|
|[loadFromWebStorage](#loadFromWebStorage)|WebStorage からセーブファイルを読み込む|
|[loadFromWebStorageBackup](#loadFromWebStorageBackup)|WebStorage 上にセーブファイルのバックアップを保存する|
|[webStorageBackupExists](#webStorageBackupExists)|WebStorage 上にセーブファイルのバックアップが存在するか確認する|
|[webStorageExists](#webStorageExists)|WebStorage 上にセーブファイルが存在するか確認する|
|[removeWebStorage](#removeWebStorage)|WebStorage からセーブファイルを削除する|
|[localFileDirectoryPath](#localFileDirectoryPath)|ローカルファイルのディレクトリパスを取得する|
|[localFilePath](#localFilePath)|ローカルファイルのパスを取得する|
|[webStorageKey](#webStorageKey)|WebStorage 用のキーを取得する|

***

### save

定義: save(savefileId, json)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|
|json|||

***

### load

定義: load(savefileId)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

***

### exists

定義: exists(savefileId)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

***

### remove

定義: remove(savefileId)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

***

### backup

定義: backup(savefileId)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

***

### backupExists

定義: backupExists(savefileId)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

***

### cleanBackup

定義: cleanBackup(savefileId)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

***

### restoreBackup

定義: restoreBackup(savefileId)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|


***

### isLocalMode

定義: isLocalMode()

***

### saveToLocalFile

定義: saveToLocalFile(savefileId, json)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|
|json|||

***

### loadFromLocalFile

定義: loadFromLocalFile(savefileId)

ローカルファイルシステム上のセーブファイルを読み込む

- ファイル名は [localFilePath](#localFilePath)(savefileId)
- データは LZString で圧縮と Base64 文字列化されているので復号する

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

#### 戻り値

()

***

### loadFromLocalBackupFile

定義: loadFromLocalBackupFile(savefileId)

ローカルファイルシステム上のセーブファイルのバックアップを読み込む

- ファイル名は [localFilePath](#localFilePath)(savefileId) + ".bak"
- データは LZString で圧縮と Base64 文字列化されているので復号する

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

#### 戻り値

()

***

### localFileBackupExists

定義: localFileBackupExists(savefileId)

ローカルファイルシステム上にセーブファイルのバックアップが存在するか確認する

- ファイル名は [localFilePath](#localFilePath)(savefileId) + ".bak"

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

#### 戻り値

(boolean)

- 存在する: true
- 存在しない: false

***

### localFileExists

定義: localFileExists(savefileId)

ローカルファイルシステム上にセーブファイルが存在するか確認する

- ファイル名は [localFilePath](#localFilePath)(savefileId)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

#### 戻り値

(boolean)

- 存在する: true
- 存在しない: false

***

### removeLocalFile

定義: removeLocalFile(savefileId)

ローカルファイルシステム上のセーブファイルを削除する

- ファイル名は [localFilePath](#localFilePath)(savefileId)

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

***

### saveToWebStorage

定義: saveToWebStorage(savefileId, json)

WebStorage にセーブファイルを保存する

- 項目名は [webStorageKey](#webStorageKey)(savefileId)
- データは LZString で圧縮と Base64 文字列化する

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|
|json||セーブデータ|

***

### loadFromWebStorage

定義: loadFromWebStorage(savefileId)

WebStorage からセーブファイルを読み込む

- 項目名は [webStorageKey](#webStorageKey)(savefileId)
- データは LZString で圧縮と Base64 文字列化されているので復号する

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

#### 戻り値

()

***

### loadFromWebStorageBackup

定義: loadFromWebStorageBackup(savefileId)

WebStorage 上にセーブファイルのバックアップを保存する

- 項目名は [webStorageKey](#webStorageKey)(savefileId) + "bak"

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

#### 戻り値

()

***

### webStorageBackupExists

定義: webStorageBackupExists(savefileId)

WebStorage 上にセーブファイルのバックアップが存在するか確認する

- 項目名は [webStorageKey](#webStorageKey)(savefileId) + "bak"

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

#### 戻り値

(boolean)

- 存在する: true
- 存在しない: false

***

### webStorageExists

定義: webStorageExists(savefileId)

WebStorage 上にセーブファイルが存在するか確認する

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

#### 戻り値

(boolean)

- 存在する: true
- 存在しない: false

***

### removeWebStorage

定義: removeWebStorage(savefileId)

WebStorage からセーブファイルを削除する

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

***

### localFileDirectoryPath

定義: localFileDirectoryPath()

ローカルファイルのディレクトリパスを取得する

#### 戻り値

(string) 実行ファイルのパス + "save/"

***

### localFilePath

定義: localFilePath(savefileId)

ローカルファイルのパスを取得する

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

#### 戻り値

(string)

- savefileId < 0: [localFileDirectoryPath](#localFileDirectoryPath)() + "config.rpgsave"
- savefileId == 0: [localFileDirectoryPath](#localFileDirectoryPath)() + "global.rpgsave"
- savefileId > 0: [localFileDirectoryPath](#localFileDirectoryPath)() + "file%1.rpgsave" (%1 に savefileId が入る)

***

### webStorageKey

定義: webStorageKey(savefileId)

WebStorage 用のキーを取得する

|引数|型|説明|
|-|-|-|
|savefileId|number|セーブファイルの番号|

#### 戻り値

(string)

- savefileId < 0: "RPG Config"
- savefileId == 0: "RPG Global"
- savefileId > 0: "RPG File%1" (%1 に savefileId が入る)
