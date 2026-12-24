# DeskBridge

**[English: Download, features & pricing](README.en.md)** | [30日間無料でダウンロード](https://deskhero.jp/deskbridge/safe-download/?utm_source=github&utm_medium=readme&utm_campaign=top_download)

ノートPCのメモから「打ち合わせ 15:00」をコピーして、隣のデスクトップPCの予定欄に貼り付ける。マウスを持ち替えずに2台を行き来する操作イメージを、[公式サイトの「22秒で見る」](https://deskhero.jp/deskbridge/?utm_source=github&utm_medium=readme&utm_campaign=meeting_demo#top)で紹介しています。

同じLAN内のWindows PCが対象です。30日間の無料体験にカード登録は不要です。会社PCで試す前に、勤務先の許可をご確認ください。

![DeskBridgeの実際のFlow画面。PCカードを画面の配置に合わせて並べます。](https://deskhero.jp/deskbridge/assets/deskbridge-flow-real.png)

実際の日本語画面です（撮影版v1.0.160、公式サイトの配布版v1.0.174）。2台のPCカードを上下に配置した例です。通常はそれぞれの画面を見ながら操作先を切り替え、必要なときはPCカードのダブルクリックで相手の画面を開けます。

DeskBridgeは、在宅勤務で手元にある自宅PCと会社支給PC、または複数台のWindows PCを、1組のマウスとキーボードで操作するためのソフトウェアです。

PCごとにマウスとキーボードを持ち替える必要はありません。画面端またはショートカットで操作先を切り替え、テキストや画像を同じLAN内で共有できます。Home版ではファイル・フォルダも転送できます。

[公式サイトから1.0.174をダウンロード](https://deskhero.jp/deskbridge/safe-download/?utm_source=github&utm_medium=readme&utm_campaign=release_174_20261224)：Ctrlキーを押している間だけ切り替える設定で、キーを離した後に画面端で別のPCへ移ってしまう問題を修正しました。通信が混み合ったときにマウス移動の送信待ちで切断が続く問題にも対処しました。リモート画面は古い映像を順に表示せず、最新の映像を優先します。目標は最大30fpsで、実際の速度は環境によって変わります。**全PCを同じエディションの1.0.174にそろえてください。1.0.169未満からは再ペアリングが必要です。** 初回は信頼できる同じLANで両PCの確認番号を直接確認して承認します。

[GitHub Releases 1.0.174](https://github.com/mazikomaple-del/DeskBridge/releases/tag/v1.0.174)でも公式サイトと同じファイルを配布しています。350件の自動テストと画面・通信の検証175項目、両版のビルドを確認しました。実機2台の操作と実際の上書き更新・再起動は未検証です。未署名のためWindowsの警告・ブロックは残ります。保護機能は無効にしないでください。[更新内容と検証範囲](https://deskhero.jp/deskbridge/safe-download/#release-update)

UAC確認画面は、そのPCで直接操作する必要があります。PCごとの接続状態表示と4言語の初回ガイドも利用できます。DB3ライセンスをお使いの場合、更新後の初回起動時はインターネットへ接続してください。

### VectorからHome版をダウンロード

[VectorのHome 1.0.173 ZIP配布ページ](https://www.vector.co.jp/download/file/winnt/net/fh793402.html)は旧版です。公式Home 1.0.173と同じアプリに、日本語・英語の案内など3文書を追加したZIPです。ZIP全体のハッシュは公式配布版と異なるため、確認には下記のVector版SHA-256をお使いください。Work Lite版は公式サイトまたはGitHub Releasesからお選びください。

30日間無料・カード登録不要の条件は同じです。Vector版も未署名のため、配布元を変えてもWindowsの警告やSmart App Controlのブロックは解消しません。保護機能は無効にしないでください。

Vector Home 1.0.173 ZIP SHA-256:

```text
77332afd157dd1bb4afae86f0541fb71bdca46e0336efd2e02e21a95407fa7ba
```

## 30日間無料

カード登録なしで、すべての機能を30日間試せます。無料期間が終了するとアプリ内に購入案内が表示され、継続利用する場合のみライセンスが必要です。

[30日間無料で試す](https://deskhero.jp/deskbridge/safe-download/) | [機能を見る](https://deskhero.jp/deskbridge/) | [料金プラン](https://deskhero.jp/deskbridge/purchase/)

## こんな方に

- 自宅PCと会社支給PCを、デスク上の1組のマウスとキーボードで操作したい方
- メインPC、サブPC、ノートPCなど、複数台のWindows PCを日常的に使う方
- PC間で文章、画像、ファイルをすばやく受け渡したい方
- デスク上に並べたPCを、それぞれのモニターを見ながら操作したい方

## 料金

**[Home・Work LiteとProの違い](https://deskhero.jp/deskbridge/purchase/#edition-license)**：HomeとWork Liteはアプリの種類、Proは30日間の試用後も使い続けるための有料ライセンスです。別の「Proアプリ」を入れ直す必要はなく、購入してもWork Liteにファイル・フォルダー転送は追加されません。

**ノートPCとデスクトップで、2台分の購入が必要ですか？** どちらもご自身で管理し、お一人で使うなら、1ライセンスで足ります。購入後は両方のPCで「ライセンス」を開き、「ライセンスキー」を入力して「認証を反映」を選びます。認証にはインターネット接続が必要です。[試用したアプリにキーを適用する手順](https://deskhero.jp/deskbridge/purchase/#trial-to-license)

まずはカード登録不要の30日間で、使いたい2台のPCの往復操作やコピー・貼り付けをお試しください。購入によってWindowsの警告やSmart App Controlのブロックが解消するわけではありません。保護機能を無効にせず、動作を確認してからご検討ください。

| プラン | 料金 | 更新 |
| --- | ---: | --- |
| 月額 | 490円/月 | 毎月、自動更新 |
| 年額 | 4,980円/年 | 毎年、自動更新 |
| 永久版 | 9,800円 | 1回払い |

すべて税込です。1ライセンスにつき、同一利用者が管理するWindows PC 4台まで利用できます。月額・年額はいつでも解約でき、支払済み期間の終了日まで利用できます。

## 主な機能

- 画面端またはショートカットによる操作PCの切り替え
- Ctrlを押している時だけPCを切り替える設定も選択可能
- マウス・キーボード共有
- テキスト、画像、ファイル、フォルダのクリップボード共有
- Work Lite版同士のペアリングコードによる接続と暗号化通信
- Windows起動時の自動起動と自動再接続
- 日本語、英語、韓国語、中国語表示

## 動作環境

- Windows 10 / 11、64bit
- 同じローカルネットワークに接続されたPC
- Home版は管理者権限を利用します
- Home版は信頼できる自宅LANでご利用ください。公衆Wi-Fiや不特定多数と共有するネットワークでの利用は推奨しません
- Work Lite版は会社PC向けの制限版です。導入前に所属組織の許可を確認してください

## 始め方

### どちらをダウンロードすればよいですか？

|  | Home | Work Lite |
| --- | --- | --- |
| 主な用途 | 自宅・個人のPC | 導入許可を得た会社PC |
| アプリ起動時の管理者権限 | 必要 | 不要 |
| EXEインストール時の管理者権限 | 必要 | 必要 |
| マウス・キーボード共有 | 対応 | 対応 |
| ファイル・フォルダの転送 | 対応 | 対象外 |

普段の自宅PCにはHome版をお選びください。Work Lite版も、勤務先の導入許可やネットワーク制限を回避するものではありません。

Work LiteをZIPから起動する場合と、EXEでインストールする場合では、必要な権限が異なります。[実画面付きのHome・Work Lite選び方ガイド](https://note.com/hal_mei/n/n90bb7be20117)では、その違いと購入前に試す手順をまとめています。開発・販売元による無料記事で、英語中心・日本語要点付きです。画像の撮影版は1.0.160で、現行版の撮影ではありません。

[Home・Work Liteを選んで無料ダウンロード](https://deskhero.jp/deskbridge/safe-download/?utm_source=github&utm_medium=readme&utm_campaign=edition_guide)

### 最初の接続

[メインPCの選び方と、操作後に戻る方法](https://deskhero.jp/deskbridge/safe-download/#main-pc-control)：使いたいマウス・キーボードをつないだPCから操作を始めます。サブPC自身のマウスでメインPCを操作する方式ではありません。Flowの指定と、画面端・切替ショートカットの確認にお使いください。

1. 信頼できる同じLANにつながった2台のWindows PCへ、同じバージョン・同じエディション（Home同士、またはWork Lite同士）を入れ、両方で起動します。会社PCは先にIT管理者の許可をご確認ください。
2. 普段のマウスとキーボードをつないでいるPCを、メインPCに決めます。
3. 両方のPCが同じ接続グループにあることを確認します。相手のカードが見えるだけでは、まだ操作できません。初回はメインPCのFlowで相手のカードを1回クリックし、**「接続を設定」** を選びます。自分が接続を始めたときだけ、PC名と両画面の6桁の番号を照合し、一致したら **相手のPCで「承認して接続」** を押します。[初回接続からマウスで往復するまでの手順](https://deskhero.jp/deskbridge/safe-download/?utm_source=github&utm_medium=readme&utm_campaign=pairing_steps#first-connection)
4. 相手のカードが「接続中」になったら、Flowで普段のマウスをつないだPCのカードを選び、「メインPCにする」を確認します。右へ移りたいPCは右、上へ移りたいPCは上に並べ、実際の机と配置方向をそろえます。
5. Ctrlが必要な設定なら、Ctrlを押しながら相手PCの方向の画面端へ動かします。移動したらCtrlを離してください。Ctrlの併用は設定で変更できます。
6. 相手PCへ移動して戻り、クリップボード共有を両PCで有効にして、メモ帳の短いテスト文をコピー・貼り付けします。パスワードや機密資料は使わないでください。相手PCを操作中は、PauseまたはCtrl+Alt+BackspaceでもこのPCへ戻せます。

**PCカードは見えるのに移動できない場合：** 操作したいPCとの接続完了、配置方向、Ctrl条件、ゲームモードとキーボード・マウス共有を順に確認してください。[日英の実画面付き確認ガイド（無料note）](https://note.com/hal_mei/n/nab13bd82e2e4)にまとめています。開発・販売元による記事で、画像は撮影版1.0.160です。すべての環境での解決を保証するものではありません。

## サポート

### 購入前によくある質問

**自宅から、会社に置いたPCを操作できますか？**

DeskBridgeは同じLAN内のPC向けです。在宅勤務では、手元にある会社支給PCと自宅PCを並べて使う場面を想定しています。

**カーソルを端へ動かすたびに切り替わりますか？**

設定で切り替え方を選べます。Ctrlキーを押している間だけ画面端で切り替える方式にも変更できます。

**無料期間が終わると自動で請求されますか？**

無料体験にはカード登録が不要です。30日間の試用期間が終わると接続機能が停止し、継続利用を希望する場合に料金プランを選んで購入します。

**家族のPCも同じライセンスで使えますか？**

1ライセンスは同一利用者が管理するPC4台までです。ご家族が別の利用者として使う場合は、それぞれのライセンスが必要です。

まずは2台で、画面の切り替えや普段の入力がご自身の環境で使えるかお試しください。

[カード登録なしで30日間試す](https://deskhero.jp/deskbridge/safe-download/?utm_source=github&utm_medium=readme&utm_campaign=faq_trial)

[お問い合わせ](https://deskhero.jp/deskbridge/contact/) | [利用規約](https://deskhero.jp/deskbridge/terms/) | [プライバシーポリシー](https://deskhero.jp/deskbridge/privacy/) | [特定商取引法に基づく表記](https://deskhero.jp/deskbridge/legal/)

このリポジトリはDeskBridgeの公開配布とリリース案内用です。ソースコードの公開リポジトリではありません。

[試用中に困った場合の相談先・伝える項目 / Support in English](SUPPORT.md)
