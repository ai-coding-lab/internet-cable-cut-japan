# internet-cable-cut-japan

日本周辺の海底ケーブルが切れたら、通信はどこへ迂回し、遅延・混雑がどう広がるかを可視化する Web アプリ。YouTube ショート（9:16）向け。

Visualizes how internet traffic from Japan reroutes through alternative submarine cables when one is cut — showing BGP withdrawal, rerouting, and congestion as a hypothesis model on top of publicly known cable names and landing stations.

## 起動 / Run

```bash
docker compose up -d --build
# http://localhost:8888
```

## 構成

- `src/index.html` … 本編ビジュアル（Canvas で海底ケーブル + パケット粒子 + HUD）
- `src/summary.html` … 補助確認用サマリー
- `src/narration-script.json` … ナレーション原稿
- `doc/` … 設計ドキュメント

## データの扱い

- 実データ: 海底ケーブル名・陸揚げ地点（TeleGeography Submarine Cable Map 等の公開情報）
- 仮説: 迂回率/遅延/混雑/パケットロス/BGP 再収束時間（簡略シミュレーションモデル）

実在インフラの正確な座標・脆弱性は表現していない。
