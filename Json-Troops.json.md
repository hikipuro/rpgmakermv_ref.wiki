# Troops.json

[[JSONデータ一覧](Json)]

Troops.json の構造

- データベースの敵グループのデータ
- data/Troops.json に配置されている
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "id": 1,
    "members": [
      {
        "enemyId": 1,
        "x": 336,
        "y": 436,
        "hidden": false
      },
      .
      .
      .
    ],
    "name": "こうもり*2",
    "pages": [
      {
        "conditions": {
          "actorHp": 50,
          "actorId": 1,
          "actorValid": false,
          "enemyHp": 50,
          "enemyIndex": 0,
          "enemyValid": false,
          "switchId": 1,
          "switchValid": false,
          "turnA": 0,
          "turnB": 0,
          "turnEnding": false,
          "turnValid": false
        },
        "list": [
          {
            "code": 0,
            "indent": 0,
            "parameters": []
          },
          .
          .
          .
        ],
        "span": 0
      },
      .
      .
      .
    ]
  },
  .
  .
  .
]
```

|項目             |型               |説明                         |
|----------------|-----------------|-----------------------------|
|id              |number           |敵グループのID                 |
|members         |Array.\<object\> |                 |
|name            |string           |                 |
|pages           |Array.\<object\> |                 |
