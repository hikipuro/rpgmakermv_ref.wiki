# Map000.json

[[JSONデータ一覧](Json)]

Map[3桁の数値].json の構造

- data/Map[3桁の数値].json に配置されている

```js
{
  "autoplayBgm": false,
  "autoplayBgs": false,
  "battleback1Name": "",
  "battleback2Name": "",
  "bgm": {
    "name": "",
    "pan": 0,
    "pitch": 100,
    "volume": 90
  },
  "bgs": {
    "name": "",
    "pan": 0,
    "pitch": 100,
    "volume": 90
  },
  "disableDashing": false,
  "displayName": "",
  "encounterList": [],
  "encounterStep": 30,
  "height": 13,
  "note": "",
  "parallaxLoopX": false,
  "parallaxLoopY": false,
  "parallaxName": "StarlitSky",
  "parallaxShow": true,
  "parallaxSx": 0,
  "parallaxSy": 0,
  "scrollType": 0,
  "specifyBattleback": false,
  "tilesetId": 2,
  "width": 17,
  "data": [1544, 1544, 1544, ... ],
  "events": [
    null,
    { /* イベントの内容 */ },
    .
    .
    .
  ]
}
```

|項目              |型               |説明                         |
|-----------------|-----------------|-----------------------------|
|autoplayBgm      |boolean          |                     |
|autoplayBgs      |boolean          |                     |
|battleback1Name  |string           |                     |
|battleback2Name  |string           |                     |
|bgm              |object           |                     |
|bgs              |object           |                     |
|disableDashing   |boolean          |                     |
|displayName      |string           |                     |
|encounterList    |Array            |                     |
|encounterStep    |number           |                     |
|height           |number           |                     |
|note             |string           |                     |
|parallaxLoopX    |boolean          |                     |
|parallaxLoopY    |boolean          |                     |
|parallaxName     |string           |                     |
|parallaxShow     |boolean          |                     |
|parallaxSx       |number           |                     |
|parallaxSy       |number           |                     |
|scrollType       |number           |                     |
|specifyBattleback|boolean          |                     |
|tilesetId        |number           |                     |
|width            |number           |                     |
|data             |Array.\<number\> |                     |
|events           |Array.\<object\> |                     |
