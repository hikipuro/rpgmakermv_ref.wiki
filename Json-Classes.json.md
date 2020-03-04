# Classes.json

[[JSONデータ一覧](Json)]

Classes.json の構造

- データベースの職業のデータ
- data/Classes.json に配置されている
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "id": 1,
    "expParams": [30, 20, 30, 30],
    "traits": [
      {
        "code": 23,
        "dataId": 0,
        "value": 1
      },
      .
      .
      .
    ],
    "learnings": [
      {
        "level": 1,
        "note": "",
        "skillId": 8
      },
      .
      .
      .
    ],
    "name": "勇者",
    "note": "",
    "params": [
      [1, 450, 500, ...],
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

|項目            |型                         |説明                         |
|---------------|---------------------------|-----------------------------|
|id             |number                     |職業のID                      |
|expParams      |Array.\<number\>           |基本設定:経験値曲線             |
|traits         |Array.\<object\>           |特徴                         |
|learnings      |Array.\<object\>           |習得するスキル                  |
|name           |string                     |基本設定:名前                  |
|note           |string                     |メモ                          |
|params         |Array.\<Array.\<number\>\> |能力値曲線                    |
