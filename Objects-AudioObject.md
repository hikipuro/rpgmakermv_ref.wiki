# AudioObject

[[オブジェクト一覧](Objects)]

AudioObject の構造

```js
{
  "name": "ファイル名",
  "volume": 100,
  "pitch": 100,
  "pan": 0,
  "pos": 0
}
```

|名前   |型    |説明|
|------|------|-|
|name  |string|オーディオファイルの名前 (拡張子なし)|
|volume|number|音量 (0 - 100)|
|pitch |number|ピッチ (0 - 100)|
|pan   |number|位相 (0 - 100)|
|pos   |number|再生位置|

**関連項目**
- [AudioManager](Classes-AudioManager)
- [System.json](Json-System.json)
