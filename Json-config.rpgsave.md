# config.rpgsave

[[JSONデータ一覧](Json)]

config.rpgsave の構造

- ローカル環境: save/config.rpgsave に配置される
- Web 環境: WebStorage の "RPG Config"

```js
{
  "alwaysDash": false,
  "commandRemember": false,
  "bgmVolume": 100,
  "bgsVolume": 100,
  "meVolume": 100,
  "seVolume": 100
}
```

|項目            |型               |説明                         |
|---------------|-----------------|-----------------------------|
|alwaysDash     |boolean          |常にダッシュ                    |
|commandRemember|boolean          |コマンドを記憶                   |
|bgmVolume      |number           |BGM音量                      |
|bgsVolume      |number           |BGS音量                      |
|meVolume       |number           |ME音量                       |
|seVolume       |number           |SE音量                       |
