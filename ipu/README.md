# IPU・環太平洋大学 岡山 おへや探し生活MAP

第1キャンパスを中心に、第2キャンパスと瀬戸・東岡山・上道の各駅を載せたA3縦の生活地図です。岡山駅前グローバルキャンパスは下部の通学案内に収録しています。Web版では居住エリア、生活施設、路線バス停の表示、施設アイコンのサイズを変更できます。

## 地理データと通学案内

- [IPU公式アクセス・第1キャンパス構内図](https://ipu-japan.ac.jp/access/)の入口配置と道路・建物を照合しました。第1キャンパスの2km円は県道から構内に進む[OSM node 1851103850](https://www.openstreetmap.org/node/1851103850)（34.726349, 134.0130695）が基準です。門本体の測量地点ではありません。
- 第1キャンパス敷地は[OSM relation 20597369](https://www.openstreetmap.org/relation/20597369)の4区画、第2キャンパス敷地は[OSM way 506955784](https://www.openstreetmap.org/way/506955784)です。第2キャンパスのラベルは敷地ポリゴン内の代表点です。第1キャンパスの建物ラベルは大学公式構内図とOSM建物を照合しました。
- スクールバスは[大学公式時刻表](https://ipu-japan.ac.jp/access/bus/)の発着駅と所要時間を案内しています。バスが走る個々の道路を示すルート線は掲載していません。
- 鉄道路線と駅は[国土数値情報 鉄道データ2024](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-N02-2024.html)（CC BY 4.0）を使用し、地図の収録範囲で抽出しました。背景はOpenFreeMap／OpenMapTiles／OpenStreetMap。
- 施設と路線バス停は2026-11-30取得のOSM API 0.6スナップショット（経度133.967～134.068、緯度34.661～34.773、42区画）を使用しました。取得範囲の対象業種に件数上限やクラスターは設定していません。運営元と照合した店舗・郵便局には出典URLを保持しています。
- 町名と点線は令和2年国勢調査の[町丁・字等境界（e-Stat）](https://www.e-stat.go.jp/help/data-definition-information/download)から対象範囲を切り出し、同名町の丁目をまとめたものです。統計上の境界を表示します。
- 瀬戸・東岡山・上道のグラデーションは駅・通学手段を比較するための目安です。徒歩到達圏、家賃や入居者分布を表すものではありません。
- `data/basemap-print.webp` は同一中心・縮尺で描画した背景地図です。WebGLを利用できない場合は、この画像に切替可能な地図レイヤーを重ねます。地図中心・縮尺や背景の更新時には、この画像も作り直します。

© OpenStreetMap contributors。OSM抽出データ [ODbL 1.0](https://www.openstreetmap.org/copyright)。
