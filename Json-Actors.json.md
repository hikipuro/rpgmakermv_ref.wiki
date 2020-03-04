# Actors.json

[JSONデータ一覧](Json)

***

![](https://hikipuro.github.io/rpgmakermv_ref/images/actor001.png)

Actors.json の構造

- データベースのアクターのデータ
- data/Actors.json に配置されている
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "id": 1,
    "battlerName": "Actor1_1",
    "characterIndex": 0,
    "characterName": "Actor1",
    "classId": 1,
    "equips": [1, 1, 2, 3, 0],
    "faceIndex": 0,
    "faceName": "Actor1",
    "traits": [
      {
        "code": 51,
        "dataId": 2,
        "value": 1
      },
      .
      .
      .
    ],
    "initialLevel": 1,
    "maxLevel": 99,
    "name": "ハロルド",
    "nickname": "",
    "note": "",
    "profile": ""
  },
  .
  .
  .
]
```

|項目            |型               |説明                         |
|---------------|-----------------|-----------------------------|
|id             |number           |アクターのID                  |
|battlerName    |string           |画像:[SV] 戦闘キャラ|
|characterIndex |number           |画像:歩行キャラの番号|
|characterName  |string           |画像:歩行キャラの名前|
|classId        |number           |基本設定:職業|
|equips         |Array.\<number\> |初期装備|
|faceIndex      |number           |画像:顔の番号|
|faceName       |string           |画像:顔の名前|
|traits         |Array.\<object\> |特徴|
|traits.code    |number           |特徴のタイプ|
|traits.dataId  |number           |特徴のデータID|
|traits.value   |number           |特徴の値|
|initialLevel   |number           |基本設定:初期レベル|
|maxLevel       |number           |基本設定:最大レベル|
|name           |string           |基本設定:名前|
|nickname       |string           |基本設定:二つ名|
|note           |string           |メモ|
|profile        |string           |基本設定:プロフィール|
