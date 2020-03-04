# Tilesets.json

[[JSONデータ一覧](Json)]

Tilesets.json の構造

- データベースのタイルセットのデータ
- data/Tilesets.json に配置されている
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "id": 1,
    "flags": [16, 1551, 1551, 1551, ... ],
    "mode": 0,
    "name": "フィールド",
    "note": "",
    "tilesetNames": ["World_A1", "World_A2", "", "", "", "World_B", "World_C", "", ""]
  },
  .
  .
  .
]
```

|項目          |型               |説明                         |
|-------------|-----------------|-----------------------------|
|id           |number           |タイルセットのID                 |
|flags        |Array.\<number\> |                 |
|mode         |number           |                 |
|name         |string           |                 |
|note         |string           |                 |
|tilesetNames |Array.\<string\> |                 |
