global.rpgsave の構造

- save/global.rpgsave に配置されている (ローカル環境の場合)
- インデックス 0 の項目は null (1 から始まる)

```js
[
  null,
  {
    "globalId": "RPGMV",
    "title": "ゲームタイトル",
    "characters": [
      ["Actor1", 0]
    ],
    "faces": [
      ["Actor1", 0]
    ],
    "playtime": "00:00:09",
    "timestamp": 1582522057755
  },
  .
  .
  .
]
```

|項目        |型                      |説明                         |
|-----------|------------------------|-----------------------------|
|globalId   |string                  |                    |
|title      |string                  |                   |
|characters |Array.\<Array.\<any\>\> |                      |
|faces      |Array.\<Array.\<any\>\> |                      |
|playtime   |string                  |                       |
|timestamp  |number                  |                       |
