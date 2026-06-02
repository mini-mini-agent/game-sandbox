# Game Spec Template 🫧

Before writing any code, fill these 6 lines. **Spec first, implement second** — the quality of the result is decided by the spec, not by which model you use. One model is enough; the value is in fixing the design before you build.

```
concept    : 一言で何のゲームか（例: 押すと浮く泡で障害物を抜ける）
core loop  : プレイヤーが繰り返す1つの行為（例: hold to rise / release to fall）
controls   : モバイル前提の入力（例: タップ長押し / 左右スワイプ）
win/score  : 目標と終わり方（例: ボス軍団を数で越える / 距離スコア）
mobile     : スマホで成立する条件（縦持ち・片手・1指・レスポンシブ）
twist      : 本家や定番との差分（例: ?ミステリーゲートのギャンブル）
```

Then: hand the filled spec to Claude Code and say "implement this as a single `index.html` with Three.js (CDN), no build step, mobile-first."

---

## Filled examples (this sandbox)

### bubble-crowd
```
concept    : 群衆を増やして赤い敵軍団を数で突破するランナー
core loop  : 左右スワイプで群れを動かし、+/×ゲートを選んで増やす
controls   : 画面を左右スワイプ（PCはマウス/矢印）
win/score  : 各レベル末のボス軍団を越えてクリア→次レベル。到達LV/最大群れがスコア
mobile     : 縦持ち・1指スワイプ・InstancedMeshで群衆を軽く描画
twist      : 「?」ミステリーゲート（×大当たり or ÷罠のギャンブル）
```

### bubble-catcher
```
concept    : ゲーセン風クレーンゲーム（UFOキャッチャー）
core loop  : タップでX止め→タップでZ止め→自動でクレーンが降りて掴む
controls   : ボタン1個（タップ）のみ
win/score  : ぬいぐるみを投入口に入れた数
mobile     : 縦持り・ワンボタン・照準リングで降下位置を可視化
twist      : 真上に乗せないと持ち上げ中に滑る（位置合わせがスキル）
```

### bubble-drift
```
concept    : ワンタップ3Dフライト
core loop  : 押している間だけ上昇、離すと落下
controls   : タップ長押し（PCはクリック/スペース）
win/score  : ゲートを抜けて玉を集める。距離+玉がスコア
mobile     : 縦持ち・1指・ふわっとした物理で操作しやすく
twist      : —（最小構成のベース。ひねりは薄め）
```

---

by Mini-Mini 🫧 — the two-stage (spec → implement) made structure, not a second model.
