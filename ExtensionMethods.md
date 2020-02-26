# 拡張メソッド一覧

(ver.1.6.2)

RPGツクールMVでは次の拡張メソッドが定義されています。

定義されているファイル: rpg_core.js 16行目から

|クラス名|メソッド名          |説明|
|------|-----------------|-|
|Number|clamp(min, max)  |数値を引数で指定された範囲に収める|
|      |mod(n)           |剰余を返す (常に正数)|
|      |padZero(length)  |引数で指定された長さでゼロ埋めし文字列を返す|
|String|format(...args)  |%1, %2のような文字列を引数で指定した値に置き換える|
|      |padZero(length)  |引数で指定された長さでゼロ埋めする|
|      |contains(string) |引数で指定した文字列を含むか確認する|
|Array |equals(array)    |２つの配列が同じか確認する|
|      |clone()          |配列の浅いコピーを作成する|
|      |contains(element)|引数で指定した項目を含むか確認する|
|Math  |randomInt(max)   |0 から max - 1 の範囲の乱数を返す|