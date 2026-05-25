# 設計ドキュメント

## ディレクトリ構成

```text
internet-cable-cut-japan/
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── README.md
├── CONVERSATION.md
├── doc/
│   └── design.md
└── src/
    ├── index.html
    ├── summary.html
    └── narration-script.json
```

## 使用ライブラリ一覧

| 種別 | 名称 | 用途 |
|------|------|------|
| ランタイム | nginx (alpine) | 静的配信 |
| 描画 | Canvas API (vanilla JS) | 地図 / ケーブル / パケット粒子 / 衝撃波 |
| スタイル | CSS Animations | HUD / CTA / タイトル / フラッシュ |
| データ | 内蔵 JS オブジェクト | ノード/ケーブル定義 |

外部 JS ライブラリは使用していない。

## コンテナレベルのデータフロー

```mermaid
flowchart LR
    Viewer[ブラウザ<br/>9:16] -->|HTTP :8888| Nginx[nginx<br/>internet-cable-cut-japan]
    Nginx --> Index[src/index.html]
    Nginx --> Summary[src/summary.html]
    Nginx --> Narration[src/narration-script.json]
```

## モジュールレベルのデータフロー

```mermaid
flowchart TD
    Nodes[NODES<br/>陸揚地座標] --> Proj[proj()<br/>lon/lat→canvas]
    Cables[CABLES<br/>ケーブル定義] --> BuildPath[buildPath()<br/>bezier sampling]
    Proj --> BuildPath
    BuildPath --> Cable[(cable.path)]
    Cable --> DrawCable[drawCable]
    Cable --> Packets[spawnPackets]
    Packets --> DrawPackets[drawPackets]
    Timeline[events<br/>0/1.1/5/10/13/16.5/22/27s] --> StateMutate[cable.state 変更]
    StateMutate --> DrawCable
    StateMutate --> HudTarget[hudTarget(t)]
    HudTarget --> SetHud[setHud<br/>線形補間]
    SetHud --> HUD[HUD DOM]
    Timeline --> Phase[phase / stages]
    Timeline --> Log[log strip]
    Timeline --> CTA[final CTA overlay]
    DrawCable --> Canvas[(canvas)]
    DrawPackets --> Canvas
    DrawPulses[drawPulses<br/>BGP withdraw] --> Canvas
```

## シーン構成（30秒）

| 時間 | フェーズ | 主な演出 |
|------|---------|---------|
| 0.0–1.1s | IMPACT (先出し) | 切断+混雑の完成形 + フラッシュ + 巨大タイトル |
| 1.1–5.0s | NORMAL | 通常時のケーブル + 青パケット粒子 |
| 5.0–10.0s | WITHDRAW | JUPITER 切断 + 赤パルス |
| 10.0–13.0s | SEARCH | FASTER/PC-1 が黄色（迂回候補） |
| 13.0–16.5s | REROUTE | 迂回先にパケット集中 |
| 16.5–22.0s | CONGESTION | FASTER が赤(overload) |
| 22.0–27.0s | 2ND CUT | SJC 切断、APG/C2C も飽和 |
| 27.0–30.0s | CTA | 「切れるのはケーブル。揺れるのは経路。」 |

## 安全方針

- 公開情報以外の物理座標を使わない
- 断定的な「全国ネット停止」表現を避け、`仮想BGPモデル` を画面・docs に明示
- 攻撃手順を連想させる細部は描かない
