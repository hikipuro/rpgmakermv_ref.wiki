![](https://hikipuro.github.io/rpgmakermv_ref/images/actor001.png)

Actors.json の構造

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
|id             |number           ||
|battlerName    |string           ||
|characterIndex |number           ||
|characterName  |string           ||
|classId        |number           ||
|equips         |Array.\<number\> ||
|faceIndex      |number           ||
|faceName       |string           ||
|faceIndex      |number           ||
|traits         |Array.\<object\> ||
|traits.code    |number           ||
|traits.dataId  |number           ||
|traits.value   |number           ||
|initialLevel   |number           ||
|maxLevel       |number           ||
|name           |string           ||
|nickname       |string           ||
|note           |string           ||
|profile        |string           ||
