# NitoTool_Pachinko

**【閉鎖方針 2026-12-05】** hall-navi が GitHub Actions のデータセンターIPを 2026-11-25 から全件 403 で弾くようになり、このサイトは毎日「イベントなし」の空ページを作るだけになった（Actions は「成功」のまま）。イベント収集は宅内の `../NitoTool_PachiData`（`collectors/hallnavi.py` が **VPN 経由**で hall-navi を取得→ローカルのビューア https://desktop-pc.tail95ab61.ts.net:4443/ ・ http://127.0.0.1:8095/ に表示）へ移管済み。GitHub の自動実行は停止済み（workflow は手動実行のみ）。リポジトリ自体の削除は KAZU さんが GitHub の画面で行う。新規の作業はしない。

パチンコ店のイベントランキング（今日・明日・明後日）を公開するサイト。GitHub Actions が毎朝 `scripts/scrape_ranking.py` を動かし、`docs/` を GitHub Pages に出す。

- **このリポジトリは公開**。独自データ・解析・メモ・店内の記録は入れない。公開ページの外に出せないものは `../NitoTool_PachiData`（ローカル専用）へ
- データベース・機種の知識・収集の道具は `../NitoTool_PachiData`。まず同フォルダの `docs/データの地図.md` を読む
- 作業前に `git pull`、作業後に push（Actions が毎日積むので）。本線のみ
