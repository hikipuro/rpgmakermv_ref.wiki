Weapons.json の構造

- データベースの武器のデータ
- data/Weapons.json に配置されている
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "id": 1,
    "animationId": 6,
    "description": "",
    "etypeId": 1,
    "traits": [
      {
        "code": 31,
        "dataId": 1,
        "value": 0
      },
      .
      .
      .
    ],
    "iconIndex": 97,
    "name": "剣",
    "note": "",
    "params": [0, 0, 10, 0, 0, 0, 0, 0],
    "price": 500,
    "wtypeId": 2
  },
  .
  .
  .
]
```

|項目             |型               |説明                         |
|----------------|-----------------|-----------------------------|
|id              |number           |武器のID                   |
|animationId     |number           |                   |
|description     |string           |                   |
|etypeId         |number           |                   |
|traits          |Array.\<object\> |                   |
|iconIndex       |number           |                   |
|name            |string           |                   |
|note            |string           |                   |
|params          |Array.\<number\> |                   |
|price           |number           |                   |
|wtypeId         |number           |                   |
