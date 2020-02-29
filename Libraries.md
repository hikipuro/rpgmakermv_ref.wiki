# ライブラリ一覧

(ver.1.6.2)

RPGツクールMVで使用されているJavaScriptライブラリの一覧

|名前|バージョン|ファイル名|説明|
|-|-|-|-|
|[PixiJS](https://www.pixijs.com/)|4.5.4|pixi.js||
|[pixi-tilemap](https://github.com/pixijs/pixi-tilemap)||pixi-tilemap.js||
|pixi-picture||pixi-picture.js||
|[FPSMeter](https://github.com/darsain/fpsmeter)|0.3.1|fpsmeter.js||
|[lz-string](https://github.com/pieroxy/lz-string)||lz-string.js||
|[iphone-inline-video](https://github.com/fregante/iphone-inline-video)||iphone-inline-video.browser.js||

## 使用されているフォント

- [M+ 1M](https://github.com/rayshan/mplus-fonts)

## PIXI の設定

rpg_core.js 5495 行目

```js
PIXI.glCore.VertexArrayObject.FORCE_NATIVE = true;
PIXI.settings.GC_MODE = PIXI.GC_MODES.AUTO;
PIXI.tilemap.TileRenderer.SCALE_MODE = PIXI.SCALE_MODES.NEAREST;
PIXI.tilemap.TileRenderer.DO_CLEAR = true;
```
