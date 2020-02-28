Skills.json の構造

- データベースのスキルのデータ
- data/Skills.json に配置されている
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "id": 1,
    "animationId": -1,
    "damage": {
      "critical": true,
      "elementId": -1,
      "formula": "a.atk * 4 - b.def * 2",
      "type": 1,
      "variance": 20
    },
    "description": "",
    "effects": [{
      "code": 21,
      "dataId": 0,
      "value1": 1,
      "value2": 0
    }],
    "hitType": 1,
    "iconIndex": 76,
    "message1": "の攻撃！",
    "message2": "",
    "mpCost": 0,
    "name": "攻撃",
    "note": "スキル１番は［攻撃］コマンドを\n選択したときに使用されます。",
    "occasion": 1,
    "repeats": 1,
    "requiredWtypeId1": 0,
    "requiredWtypeId2": 0,
    "scope": 1,
    "speed": 0,
    "stypeId": 0,
    "successRate": 100,
    "tpCost": 0,
    "tpGain": 10
  },
  .
  .
  .
]
```

|項目             |型               |説明                         |
|----------------|-----------------|-----------------------------|
|id              |number           |スキルのID                    |
|animationId     |number           |アニメーションのID               |
|damage          |object           |ダメージ                      |
|description     |string           |説明                         |
|effects         |Array.\<object\> |スキルのID                    |
|hitType         |number           |スキルタイプ                    |
|iconIndex       |number           |アイコンのインデックス             |
|message1        |string           |メッセージ1                    |
|message2        |string           |メッセージ2                    |
|mpCost          |number           |消費MP                       |
|name            |string           |名前                         |
|note            |string           |メモ                         |
|occasion        |number           |スキルのID                    |
|repeats         |number           |スキルのID                    |
|requiredWtypeId1|number           |必要武器1                     |
|requiredWtypeId2|number           |必要武器2                     |
|scope           |number           |スキルのID                    |
|speed           |number           |スキルのID                    |
|stypeId         |number           |スキルのID                    |
|successRate     |number           |スキルのID                    |
|tpCost          |number           |消費TP                       |
|tpGain          |number           |スキルのID                    |
