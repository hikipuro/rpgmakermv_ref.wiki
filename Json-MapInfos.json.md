# MapInfos.json

[[JSONデータ一覧](Json)]

MapInfos.json の構造

- data/MapInfos.json に配置されている
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "id": 1,
    "expanded": false,
    "name": "オープニング",
    "order": 1,
    "parentId": 0,
    "scrollX": 832,
    "scrollY": 640
  },
  .
  .
  .
]
```

|項目          |型               |説明                         |
|-------------|-----------------|-----------------------------|
|id           |number           |マップのID                     |
|expanded     |boolean          |                     |
|name         |string           |                     |
|order        |number           |                     |
|parentId     |number           |                     |
|scrollX      |number           |                     |
|scrollY      |number           |                     |
