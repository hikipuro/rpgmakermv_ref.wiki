# $plugins

[[JSONデータ一覧](Json)]

$plugins の構造

- プラグイン管理のデータ
- js/plugins.js に配置されている

```js
[
  {
    "name": "プラグインの名前",
    "status": true,
    "description": "プラグインの説明",
    "parameters": {
      "パラメータ1": "値１",
      "パラメータ2": "値2",
      .
      .
      .
    }
  },
  .
  .
  .
]
```

|項目        |型      |説明                          |
|-----------|--------|-----------------------------|
|name       |string  |プラグインの名前                 |
|status     |boolean |プラグイン有効: true, 無効: false|
|description|string  |プラグインの説明                 |
|parameters |object  |プラグインの設定内容              |
