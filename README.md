# 反応拡散系 チューリングパターン Canvas

## 機能
Gray-Scott反応拡散モデルを使ってチューリングパターン（スポット・縞模様・迷路状パターン）をリアルタイムに生成するシミュレーター。200×200グリッドを512pxキャンバスに拡大表示。

## 使い方
1. フィード率（F）・キル率（k）・拡散率スライダーでパラメータを調整
2. プリセットボタン（スポット/縞/迷路）でパラメータを一括設定
3. 「リセット」ボタンで初期状態に戻す
4. 「PNG 保存」ボタンで現在のパターンをダウンロード
5. シミュレーションは自動的にループ実行される

## 技術スタック
- HTML5 Canvas 2D API + OffscreenCanvas
- Gray-Scott反応拡散モデル（Float32Array計算）
- Tailwind CSS（CDN）
- Vanilla JavaScript（requestAnimationFrame ループ）
