# Enemies.json

[[JSONデータ一覧](Json)]

Enemies.json の構造

- データベースの敵キャラのデータ
- data/Enemies.json に配置されている
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "id": 1,
    "actions": [
      {
        "conditionParam1": 0,
        "conditionParam2": 0,
        "conditionType": 0,
        "rating": 5,
        "skillId": 1
      },
      .
      .
      .
    ],
    "battlerHue": 0,
    "battlerName": "Bat",
    "dropItems": [
      {
        "dataId": 1,
        "denominator": 1,
        "kind": 0
      },
      .
      .
      .
    ],
    "exp": 0,
    "traits": [
      {
        "code": 22,
        "dataId": 0,
        "value": 0.95
      },
      .
      .
      .
    ],
    "gold": 0,
    "name": "こうもり",
    "note": "",
    "params": [200, 0, 30, 30, 30, 30, 30, 30]
  },
  .
  .
  .
]
```

|項目             |型               |説明                         |
|----------------|-----------------|-----------------------------|
|id              |number           |敵キャラのID                   |
|actions         |Array.\<object\> |                   |
|battlerHue      |number           |                   |
|battlerName     |string           |                   |
|dropItems       |Array.\<object\> |                   |
|exp             |number           |                   |
|traits          |Array.\<object\> |                   |
|gold            |number           |                   |
|name            |string           |                   |
|note            |string           |                   |
|params          |Array.\<number\> |                   |
