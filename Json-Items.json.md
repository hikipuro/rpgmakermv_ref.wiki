Items.json の構造

- データベースのアイテムのデータ
- data/Items.json に配置されている
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "id": 1,
    "animationId": 41,
    "consumable": true,
    "damage": {
      "critical": false,
      "elementId": 0,
      "formula": "0",
      "type": 0,
      "variance": 20
    },
    "description": "",
    "effects": [{
      "code": 11,
      "dataId": 0,
      "value1": 0,
      "value2": 500
    }],
    "hitType": 0,
    "iconIndex": 176,
    "itypeId": 1,
    "name": "ポーション",
    "note": "",
    "occasion": 0,
    "price": 50,
    "repeats": 1,
    "scope": 7,
    "speed": 0,
    "successRate": 100,
    "tpGain": 0
  },
  .
  .
  .
]
```

|項目             |型               |説明                         |
|----------------|-----------------|-----------------------------|
|id              |number           |アイテムのID                    |
|animationId     |number           |                    |
|consumable      |boolean          |                    |
|damage          |object           |                    |
|description     |string           |                    |
|effects         |Array.\<object\> |                    |
|hitType         |number           |                    |
|iconIndex       |number           |                    |
|itypeId         |number           |                    |
|name            |string           |                    |
|note            |string           |                    |
|occasion        |number           |                    |
|price           |number           |                    |
|repeats         |number           |                    |
|scope           |number           |                    |
|speed           |number           |                    |
|successRate     |number           |                    |
|tpGain          |number           |                    |
