# バビロンの空中庭園

Blender と Three.js で構成した、四層の庭園を歩ける WebGL 2 作品です。庭園の配置と給水経路は想像復元です。水際の焼成レンガと瀝青の表現は[バビロン遺跡の保全資料](https://whc.unesco.org/document/168481#page=59)、釉薬装飾は[イシュタル門の研究](https://isaw.nyu.edu/publications/newsletters/025/ishtar)を参考にしました。池畔の跳ねつるべは[ニネヴェの浮彫に描かれた灌漑装置](https://watermachines.mpiwg-berlin.mpg.de/node_875.html)を参考にした静止模型です。

## 起動

```sh
npm ci
npm run dev
```

表示されたローカル URL を WebGL 2 対応ブラウザで開きます。生成済みのモデルを同梱しているため、閲覧時に Blender は不要です。配信用のファイルは `npm run build` で `dist/` に出力されます。サイトのルートに配置してください。

## 散策

- 画面をクリックすると散策を開始します。マウスで見回し、WASD または矢印キーで移動します。Shift で早歩き、Space でジャンプ、Esc でカーソルを戻します。
- 最初の水盤に沿って花壇の間を進み、左手の広い階段か、右手のヤシの向こうにある細い階段へ向かいます。各階段の外側には石のスロープがあります。
- 右上のボタンで水音、視点リセット、言語を操作できます。右下の太陽、夕日、月で時間帯が切り替わります。
- タッチ端末では左のスティックで移動し、画面をドラッグして見回します。右下でジャンプし、右上の × で散策を終了します。

## モデルの再生成

```sh
blender --background --factory-startup --python-exit-code 1 --python scripts/build_gardens.py
```

macOS でシンボリックリンク経由の起動時に Python が見つからない場合は、先頭のコマンドに `/Applications/Blender.app/Contents/MacOS/Blender` を指定します。

- `scripts/geometry.py` で形状と材質、`ornament.py` で装飾、`botany.py` で植生、`irrigation.py` で水路と揚水設備、`layout.py` で配置を定義します。1 単位は 1 m です。
- `public/models/gardens.glb` と `public/models/garden.json` は同じ座標系を共有します。建物を変更したら両ファイルを同時に更新してください。
- `public/draco/` のデコーダーは Three.js 付属の glTF 用 Draco デコーダーです。フォントは Fontsource の Cormorant Garamond と Manrope を使用しています。

## 検証

`npm test` は両側の階段とスロープ、壁、柱、水盤、テラス端、ジャンプを検査します。ビルド後に `CHROMIUM_PATH=/path/to/chromium node tests/browser.mjs` を実行すると、ローカル Chromium で描画と操作を検査し、OS の一時フォルダにプレビュー画像を保存します。
# hanging-gardens
