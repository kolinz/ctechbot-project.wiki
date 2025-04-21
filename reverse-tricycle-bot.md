# Reverse Tricycle (二輪駆動三輪ロボットカー) with Node-RED
## 概要
前輪の２輪で前進や後退、左回転、右回転、停止の制御を行うロボットです。後輪はボールキャスターを使用しています。スマートフォン等のWebブラウザで、インターネットを使い、クラウドサービス上で動くビジュアルプログラミングツールの「Node-RED」を介して、マイコンボードのobniz Board 1Y（以下 obniz Board）を用いてロボットを制御します。また、LEDの点灯を制御することもできます。

This robot car uses two front wheels to control forward and backward movement, left rotation, right rotation, and stop. The rear wheels use ball casters. The robot is controlled using a web browser such as a smart phone, using the Internet, via Node-RED running on IBM Cloud, etc.

![ctechbot-tricycle-image](https://user-images.githubusercontent.com/16685896/183144062-0c4641f0-18a6-4682-a239-4e2fb057ef14.png)

### システム構成
* ビジュアルプログラミングツールのNode-RED環境が必要です。ここでは「[IBM Cloud Code Engine](https://www.ibm.com/jp-ja/products/code-engine)」を使用しています。
  * Node-RED環境は、WatsonなどのAIサービスや天気予報サービスなどを使用しない場合は、「IBM Cloud Code Engine」の代わりに「[Github Codespaces](https://github.co.jp/features/codespaces)」や「[PaizaCloud](https://paiza.cloud/ja/)」を使用することも可能です。「Github Codespaces」におけるNode-RED環境の構築手順は、「[Github Codespaces を用いた開発環境および検証環境構築（Node-REDを例に）](https://mydocument.atlassian.net/wiki/spaces/support4textbook/pages/1754660913/Github+Codespaces+Node-RED)」をご覧ください。

![system-image01](https://user-images.githubusercontent.com/16685896/183301554-e38828aa-eb47-4d3c-a826-ef5b56fda941.png)

obniz Boardに、モーターやLED等を接続。

![ctechbot-tricycle-haisen-image1](https://user-images.githubusercontent.com/16685896/183441932-86182b0e-4205-430f-8ebe-b345bd110732.png)

モーターの配置例。

![ctechbot-tricycle-haisen-motor1](https://user-images.githubusercontent.com/16685896/183442791-dad03239-446a-48ae-b8af-5351ea36a4af.png)

モーターにジャンパワイヤをはんだ付けし、obniz Board に接続。

![ctechbot-tricycle-haisen-motor2](https://user-images.githubusercontent.com/16685896/183442290-58fcf6b5-fee1-4f78-993b-5bf96c0dbc69.png)

# 必要なもの
## 作業環境
[作業環境](https://github.com/kolinz/ctechbot-project/wiki/%E4%BD%9C%E6%A5%AD%E7%92%B0%E5%A2%83)を参照のこと

## 構成部品
家電量販店やAmazon等で手に入る部品で構成しています。時期や通販サイトにより価格が変動するため、記載の金額よりも安く済むことがあります。

### LEDやセンサー等をまとめ買いする場合
| 部品名 | 販売元 | 価格(円) |　メモ |
| :----- |  :----- | :----- | :----- |
| ツインモーターギヤーボックス  | タミヤ  | 924 | モーター付き。よりパワーが必要なときは、ダブルギヤボックス（左右独立４速タイプ）を選ぶ。 |
| ユニバーサルプレート(2枚セット) | タミヤ  | 660 | |
| スポーツタイヤセット(56mm径) | タミヤ | 594 | |
| ボールキャスター （2セット入） | タミヤ | 396 | |
| モバイルバッテリ | コンビニや家電量販店など | 1,100 | 大体1000円前後で買える。USB出力の乾電池式モバイルバッテリーでも良い。 |
| ジャンパワイヤ(オス～オス) | Sparkfun | 652 | 10本入り。スイッチサイエンスなど、電子部品販売店で買える。モーターにジャンパワイヤをハンダ付します。|
| USBケーブル| 特に問わない | 110 | 100均で買えるものでOK。充電できること。USB micro-B。モバイルバッテリーとobniz Boardの接続に使用。 |
| obniz starter kit | obniz | 8,800 | obniz Boardと、LEDや温度センサー、人感センサー、距離センサーなど８つの拡張部品がセットになっているので個別に買うよりもお得。LEDやセンサーが不要であれば、obniz Board(定価 6,090円)単体でも良い。obniz公式ストアやAmazonで買える。|

### モーターを動かすのみで最低限の構成にしたい場合
| 部品名 | 販売元 | 価格(円) |　メモ |
| :----- |  :----- | :----- | :----- |
| ツインモーターギヤーボックス  | タミヤ  | 924 | モーター付き。よりパワーが必要なときは、ダブルギヤボックス（左右独立４速タイプ）を選ぶ。 |
| ユニバーサルプレート(2枚セット) | タミヤ  | 660 | |
| スポーツタイヤセット(56mm径) | タミヤ | 594 | |
| ボールキャスター （2セット入） | タミヤ | 396 | |
| モバイルバッテリ | コンビニや家電量販店など | 1,100 | 大体1000円前後で買える。USB出力の乾電池式モバイルバッテリーでも良い。 |
| ジャンパワイヤ(オス～オス) | Sparkfun | 652 | 10本入り。スイッチサイエンスなど、電子部品販売店で買える。モーターにジャンパワイヤをハンダ付します。|
| USBケーブル| 特に問わない | 110 | 100均で買えるものでOK。充電できること。USB Type-C。モバイルバッテリーとobniz Board 1Yの接続に使用。 |
| obniz Board 1Y | obniz | 6,930 | obniz公式ストアやAmazonで買える。|

## 工具
最近は、「はんだこて」や「はんだ」が100均等で買えます。
 - ニッパー。ない場合は、爪切り。100均で買えるニッパーでも十分です。
 - はんだこて
 - はんだ (電子工作用)
 - ドライバー(特にプラス)
 - ビニールテープ (色は好み) << モバイルバッテリーの固定に使用。
 - ビニタイ適量(最低 2本は必要) << 袋を閉じる際に用いるねじねじするやつ。カラータイとも言う。obniz Boardを車体に取り付ける際に使用。

## 制御プログラムの開発および運用環境
制御プログラムは、Node-RED環境を用います。インターネット上で、Wehブラウザを通してNode-RED環境を利用できれば良いです。WatsonなどのAIサービスや天気予報サービスなどを使用しない場合は、「IBM Cloud Code Engine」の代わりに「Github Codespaces」や「PaizaCloud」を使用することも可能です。

### Node-RED イメージ
<img width="1115" alt="ctechbot-node-red-image" src="https://user-images.githubusercontent.com/16685896/183443740-e0343e99-bbde-4f9a-8fce-02b736e95bf6.png">

### Node-RED 使用ノード

下記ノードを使用可能にした後、フローファイル([flows.json](https://github.com/kolinz/ctechbot-project/blob/main/node-red/flows.json))をNode-REDにインポートしてください。

| ノード名 | 区分 | パッケージ名|　ライセンス |
| :----- |  :----- | :----- | :----- |
| http in | 標準 | node-red | Apache-2.0 |
| http response | 標準 | node-red | Apache-2.0 |
| template | 標準 | node-red | Apache-2.0 |
| obniz-function | 追加パッケージ | node-red-contrib-obniz | MIT |
| button | 追加パッケージ | node-red-dashboard | Apache-2.0 |
| iframe | 追加パッケージ | node-red-node-ui-iframe | Apache-2.0 |

インポート後、templateノードをダブルクリックし、0000-0000となっているobniz IDをお使いのobniz BoardのIDに変更します。また、obniz-functionノードをダブルクリックし、こちらもobniz IDを書き換えます。