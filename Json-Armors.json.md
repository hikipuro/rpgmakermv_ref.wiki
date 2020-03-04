# Armors.json

[[JSONデータ一覧](Json)]

Armors.json の構造

- データベースの防具のデータ
- data/Armors.json に配置されている
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "id": 1,
    "atypeId": 5,
    "description": "",
    "etypeId": 2,
    "traits": [
      {
        "code": 22,
        "dataId": 1,
        "value": 0
      },
      .
      .
      .
    ],
    "iconIndex": 128,
    "name": "盾",
    "note": "",
    "params": [0, 0, 0, 10, 0, 0, 0, 0],
    "price": 300
  },
  .
  .
  .
]
```

|項目             |型               |説明                         |
|----------------|-----------------|-----------------------------|
|id              |number           |防具のID                      |
|atypeId         |number           |                      |
|description     |string           |                      |
|etypeId         |number           |                      |
|traits          |Array.\<object\> |                      |
|iconIndex       |number           |                      |
|name            |string           |                      |
|note            |string           |                      |
|params          |Array.\<number\> |                      |
|price           |number           |                      |
