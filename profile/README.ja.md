<p align="center">
  <a href="https://atrn.ai/ja/"><img src="https://atrn.ai/img/og-ja.jpg" alt="エテリオン — ビルをソフトウェアのように運用します。" width="100%"></a>
</p>

<p align="center"><a href="https://github.com/aetherion-dt">English</a> · <a href="https://github.com/aetherion-dt/.github/blob/main/profile/README.ko.md">한국어</a> · <b>日本語</b></p>

<p align="center">
  <b>BIM · エネルギーシミュレーション · デジタルツイン</b><br>
  エテリオン（Aetherion）は、ビル向けデジタルツインプラットフォーム <b>FACADE</b> を開発し、精密なBIM制作とEnergyPlusベースのエネルギーシミュレーションを単一チームで手がけています。韓国・ソウル。
</p>

<p align="center">
  <a href="https://atrn.ai/ja/">ウェブサイト</a> ·
  <a href="https://www.youtube.com/watch?v=89jegSoIGGw">製品ツアー動画（英語）</a> ·
  <a href="https://www.linkedin.com/company/aetherion-dt">LinkedIn</a> ·
  <a href="https://www.youtube.com/@aetherion-dt">YouTube</a> ·
  <a href="mailto:atrn@atrn.ai">atrn@atrn.ai</a>
</p>

---

## Aetherion Open Source

運用シミュレーション · [世界10か所の照明比較](https://labs.atrn.ai/demo/building-gym/lighting/studio.html?site=sg) · [100フロアの換気障害](https://labs.atrn.ai/demo/building-failure-lab/campus/campus.html) · [在室信号の欠測を探す](https://labs.atrn.ai/demo/occupancy-engine/campus/scale.html?role=desk) · [会議室600室を検索](https://labs.atrn.ai/demo/room-intelligence/campus/campus.html?role=staff) · [高層ビルの朝の混雑](https://labs.atrn.ai/demo/elevator-lab/campus/peak.html) · [空間別の騒音比較](https://acoustic.atrn.ai/rooms/?scale=campus&role=desk) · [街区の管理と現場点検](https://city.atrn.ai/?role=desk&scale=100)


**[エテリオンのオープンソースを見る ↗](https://labs.atrn.ai/ja/)**

ブラウザで8つのオープンソース実験を試せます。各ガイドには再現手順とモデルの限界をまとめました。

### 01　Acoustic Studio

<a href="https://acoustic.atrn.ai/"><img width="100%" src="https://raw.githubusercontent.com/aetherion-dt/acoustic-studio/main/acoustic-v26.png" alt="Acoustic Studio · V26"></a>

**部屋の響きを変更前と変更後で比べましょう。** スマホを固定し、3回の測定結果を保存します。カーテンを閉めてもう一度測り、3Dでスピーカーや吸音パネルの配置を比較できます。

<b><a href="https://acoustic.atrn.ai/">ブラウザで試す ↗</a></b> · <a href="https://github.com/aetherion-dt/acoustic-studio">コード</a><br> <a href="https://github.com/aetherion-dt/acoustic-studio#japanese-guide">スマホでの使い方</a>

<sub>右上の EN → Measure → Phone only を選びます。同一端末での相対比較用です。</sub>

### 02　Edge Vision

<a href="https://vision.atrn.ai/watch.html?lang=ja"><img width="100%" src="https://raw.githubusercontent.com/aetherion-dt/aetherion-edge-vision/main/docs/images/watch.ja.jpg" alt="駐車場の映像で2つのモデルの人物検出結果を比較"></a>

<p>同じ映像で2つのAIモデルが検出した人数を比べ、結果が異なる次の場面に移動できます。</p>

<b><a href="https://vision.atrn.ai/watch.html?lang=ja">4つの場面を比較 ↗</a></b> · <a href="https://github.com/aetherion-dt/aetherion-edge-vision">コード</a><br>

<sub><a href="https://github.com/aetherion-dt/aetherion-edge-vision/blob/main/media/SOURCES.ja.md">映像出典</a> · MEVA KF1 · Kitware / IARPA · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></sub>

### 03　Open City

バス路線を変更して、店舗と公共施設の両方に近いバス停を探します。シミュレーションでは距離を比較できますが、実際の横断の安全性は別途確認が必要です。

**[都市シミュレーションを開く ↗](https://city.atrn.ai/)** · [ソースコード](https://github.com/aetherion-dt/open-city-oss) · [地図・写真の出典](https://github.com/aetherion-dt/open-city-oss/blob/main/docs/notices/README.md)

### 04　Elevator Lab

[エレベーターの配車別に待ち行列を再生](https://labs.atrn.ai/demo/elevator-lab/?lang=ja)

[![長い待ち時間を減らせる配車方式は？](https://labs.atrn.ai/elevator-lab.png)](https://labs.atrn.ai/demo/elevator-lab/)

**長い待ち時間を減らせる配車方式は？** 「過負荷・900」を選び、運行設定で「全員の降車まで延長」を有効にして「10分時点」を押します。10分時点で乗れた人の待ち時間の95パーセンタイルは先着順が5秒短く、全員を含めると先着順2,405秒、ゾーン別2,357秒と逆転します。

**[デモを開く ↗](https://labs.atrn.ai/demo/elevator-lab/)** · [ガイド](https://labs.atrn.ai/ja/elevator-lab/) · [ソースコード](https://github.com/aetherion-dt/elevator-lab) · MIT

### 05　Building Failure Lab

[![予備ファン1台でどの部屋から復旧する？](https://labs.atrn.ai/building-failure-lab.png)](https://labs.atrn.ai/demo/building-failure-lab/)

**予備ファン1台でどの部屋から復旧する？** 3D模型を回して講堂を選びます。25分後に予備ファンで北側の給気が戻ります。同じ時点で「起動失敗」を選ぶと、給気が止まった部屋の人数が32人から72人に増えます。

**[デモを開く ↗](https://labs.atrn.ai/demo/building-failure-lab/)** · [ガイド](https://labs.atrn.ai/ja/building-failure-lab/) · [ソースコード](https://github.com/aetherion-dt/building-failure-lab) · MIT

[Air Quality Replay · 厨房のフードを遅らせたら？](https://labs.atrn.ai/demo/building-failure-lab/air-replay/) · [GitHub](https://github.com/aetherion-dt/building-failure-lab/tree/main/air-replay)

### 06　Building Gym

[週末・祝日の電力予測を検証](https://labs.atrn.ai/demo/building-gym/operations/?lang=ja&role=year#calendarReview) · [空調の異常時と正常時の実測比較](https://labs.atrn.ai/demo/building-gym/operations/?lang=ja&role=portfolio&review=hvac)

[建物別の点検](https://labs.atrn.ai/demo/building-gym/operations/?lang=ja&role=portfolio) · オフィスの夜間電力の実測記録と、模擬照明設備の点検順を確認できます。

[無人時の照明点検](https://labs.atrn.ai/demo/building-gym/operations/?lang=ja&role=owner#idlePanel) · 消灯までの時間を変え、照明と空調の消費電力量を3Dで比較できます。

[季節別の電力と予測誤差](https://labs.atrn.ai/demo/building-gym/operations/?lang=ja&role=year)。2025年の気象記録を3Dで再生できます。積算電力量を比較し、別途TalTechのメーターとポルトガルの電力使用記録で日別の予測誤差も確認できます。

[24室の照明・冷暖房の消費電力量を比較](https://labs.atrn.ai/demo/building-gym/operations/?lang=ja&role=owner)。時間帯を選ぶと、ピーク時に最も電力を使った部屋を3Dで確認できます。シミュレーションの結果です。

[![人が来てから冷房を入れるとどうなる？](https://labs.atrn.ai/building-gym.png)](https://labs.atrn.ai/demo/building-gym/)

**人が来てから冷房を入れるとどうなる？** 夏、シード42、容量6 kWでは在室に応じた制御で消費電力量が106.27 kWhから70.57 kWhに減り、快適範囲を外れた在室時間は0時間から6時間に増えます。温度信号をOfflineにしてみましょう。

[照明シミュレーション（韓国語） · 3D](https://labs.atrn.ai/demo/building-gym/lighting/twin.html) · [48,000](https://labs.atrn.ai/demo/building-gym/lighting/)

**[デモを開く ↗](https://labs.atrn.ai/demo/building-gym/)** · [ガイド](https://labs.atrn.ai/ja/building-gym/) · [ソースコード](https://github.com/aetherion-dt/building-gym) · MIT

### 07　Occupancy Engine

[![空室か、センサーの欠測か？](https://labs.atrn.ai/occupancy-engine.png)](https://labs.atrn.ai/demo/occupancy-engine/)

**空室か、センサーの欠測か？** 5フロアの在室推定と欠測を15分単位で確認します。

[Demo](https://labs.atrn.ai/demo/occupancy-engine/) · [Labs](https://labs.atrn.ai/ja/occupancy-engine/) · [GitHub](https://github.com/aetherion-dt/occupancy-engine) · MIT

### 08　Room Intelligence

[![7人でビデオ会議を開ける部屋は？](https://labs.atrn.ai/room-intelligence.png)](https://labs.atrn.ai/demo/room-intelligence/visitor.html)

**7人でビデオ会議を開ける部屋は？** 人数、設備、開始時刻から部屋を探します。

[Demo](https://labs.atrn.ai/demo/room-intelligence/visitor.html) · [Labs](https://labs.atrn.ai/ja/room-intelligence/) · [GitHub](https://github.com/aetherion-dt/room-intelligence) · MIT

### 私たちの仕事
- **設計ファイルから運用画面へ。** BIMモデルがそのまま運用画面になり、設備・センサー・アラートの位置を3Dで示します。
- **ビルに聞く。** AIがビルについての質問に答え、根拠となった設備とデータを3Dで示します。
- **計画できるエネルギー。** EnergyPlusベースのシミュレーションで、改修や運用の判断を支えます。
- **既存のビルにそのまま。** ビルが既に使っているBACnet/IP・Modbusで接続し、クラウドまたは閉域網に導入できます。

### 導入事例
- **ファクトリアル聖水（ソウル）** — 韓国の建物で初めてSmartScore Goldを取得したビルです。デジタルツイン領域をサムスン電子b.IoTと共同で遂行し、1,000点以上の制御ポイントを一つのプラットフォームで扱います。（[導入事例](https://atrn.ai/ja/reference/)）
- **光化門の梨花ビル（ソウル）** — エテリオンのオフィスがあるビルで、FACADEのデジタルツインとして構築しました。（[事例記事](https://atrn.ai/ja/insights/ehwa-building-digital-twin/) · [動画](https://www.youtube.com/watch?v=rLwOPrdK5wM)）

### CES 2027でお会いしましょう
韓国国土交通部 AX-Sprint パビリオン、**ブース36111**、LVCC South Hall 2、ラスベガス · 2027年1月6日〜9日（[詳細](https://atrn.ai/ja/insights/ces-2027/)）

### 関連記事
[BIMからデジタルツインへ](https://atrn.ai/ja/insights/bim-to-digital-twin/) · [デジタルツイン導入チェックリスト](https://atrn.ai/ja/insights/digital-twin-checklist/) · [ビルデータ用語10選](https://atrn.ai/ja/insights/building-data-glossary/)
