# 全国マスターデータ（MYTM 用）

日本全国の高速道路・ランプ・IC／SIC／JCT／SA／PA／料金所・道の駅・トンネルと橋・道路の索引（制限速度つき）・読みの辞書・入浴の辞書のデータです。アプリ MYTM（MY旅メモ）が取って使います。
データは OpenStreetMap から作っています。毎月 1 回ほど作り直し、中身が変わったときだけ新しい版を置きます。

## 出典とライセンス
- © OpenStreetMap contributors（https://www.openstreetmap.org/copyright）
- 道の駅の一部の位置は、国土地理院の住所検索（https://maps.gsi.go.jp/）で公式の住所から求めました。
- データのライセンスは ODbL 1.0（Open Database License。https://opendatacommons.org/licenses/odbl/1-0/）。LICENSE を見てください。
- 入浴の辞書・読みの辞書は事実（名前・読みなど）だけを書いています。

## ファイル（data/。毎回上書き。形は format 2）
- `master_version.json`（gzip にしていません）：`format`・`version`（`yyyyMMddHHmm`）・`created`・`osm_base`・`counts`・`files`（`name`・ほどいた中身の `bytes` と `sha256`）など。
- `roads_highway.json.gz`：高速道路・自動車専用道の路線と線（制限速度・車線・トンネル／橋の id）
- `roads_links.json.gz`：ランプの線
- `facilities_highway.json.gz`：IC・SIC・JCT・SA・PA・料金所（表示の名前・読み・英語・ローマ字）
- `facilities_michinoeki.json.gz`：道の駅
- `stamp_rallies.json.gz`：道の駅スタンプラリーと対象の道の駅
- `facilities_general.json.gz`：一般道の施設（高速の施設にならなかった IC・SIC・JCT と、一般道の PA。近くの一般道の種類・番号・名前 `road` つき）
- `points.json.gz`：施設の点（入口・出口などの role・向き・行き先）
- `structures.json.gz`：名前のあるトンネル・橋
- `index/NNNN.json.gz`：道路の索引（1次メッシュごと。制限速度つき）
- `yomi_dictionary.json.gz`：読みの辞書
- `bath_dictionary.json.gz`：入浴の辞書

`.gz` は UTF-8 の JSON を gzip にしたものです。`sha256` は gzip をほどいた中身のものなので、中身が同じファイルは前の版と同じ値になります。変わったファイルだけ取り直せます。ファイルどうしは id でつながります（OSM の番号から。点・線 n123・w456、施設 f-n123、路線 r-<番号>）。
