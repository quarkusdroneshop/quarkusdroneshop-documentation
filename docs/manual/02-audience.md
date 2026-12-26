# 2. 会場の QR コード注文 (quarkusdroneshop-web)

[目次へ](README.md)

会場の観客が、スマートフォンから注文するための画面です。名前などの個人情報は入力しません。ニックネームは自動で付きます。見積り機能 (`DRONESHOP_CONFIGURATOR_ENABLED=true`) が必要です。

## 2.1 進行者: 会場に映す

ショップの「ショップについて」にある「QR コードで注文する画面」か、`/audience/board` を開いて投影します。

![会場の注文状況](images/web-19-board.png)

QR コード、注文ページの URL、受付の状態、注文の一覧 (ニックネーム、構成、状況、発送の目安) を表示します。

## 2.2 進行者: 受付を開始・終了する

画面の下の「進行者の操作」を開きます。

![進行者の操作](images/web-20-board-admin.png)

1. 進行者のトークン (`DRONESHOP_AUDIENCE_ADMIN_TOKEN`) を入力します。トークンの払い出しかたは [2.5](#25-進行者-トークンを払い出す) を見てください。
2. 「受付を開始」を押します。**前の回の注文は一覧から消えます。**
3. 終えるときは「受付を終了」を押します。

受付を開始していない間、観客の画面には「受付の開始をお待ちください」と出ます。

## 2.3 観客: 注文する

QR コードを読み取り、3つの構成から1つを押します。

<img src="images/web-21-audience-menu.png" alt="構成を選ぶ" width="300">

| 構成 | 機体 |
|---|---|
| かんたん | QDC-A101 |
| 空撮 | QDC-A104-AT (オプション付き) |
| プロ | QDC-A105-Pro01 |

## 2.4 観客: 状況を見る

注文すると、自分のニックネーム、状況、発送の目安が表示されます。表示は自動で更新されます。

<img src="images/web-22-audience-mine.png" alt="自分の注文" width="300">

注文は、1台の端末につき1件です。棚の在庫を超えた分は、模擬の製造ラインで作り、状況に「(模擬製造)」と出ます。

## 2.5 進行者: トークンを払い出す

進行者のトークンは、**A サイト** の Secret `web-audience` (キー `admin-token`) です。web の Pod が `DRONESHOP_AUDIENCE_ADMIN_TOKEN` として読みます。Secret が無いと、受付は開けられません。画面やリポジトリには書かれていないので、デモの前に、次のどちらかで用意します。

### 払い出す (初回。Secret が無いとき)

A サイトにログインした状態で、次を実行します (`quarkusdroneshop-ansible` のディレクトリ)。ランダムな値で、Secret を作ります。**すでに Secret があるときは、変更しません。** 値は、画面にも、コマンドの引数にも出ません。

```bash
./script/factory-demo.sh prepare --site A --apply
```

`./droneshop.sh up` の `factory-prepare` ステージでも、同じ Secret が作られます。作ったあとは、web を再起動して、値を読み込ませます。

```bash
oc rollout restart deployment/web -n quarkusdroneshop-demo
```

### 取り出す (デモの当日)

トークンを、クリップボードに入れます (画面には出しません)。進行者の画面の入力欄に、貼り付けます。

```bash
oc get secret web-audience -n quarkusdroneshop-demo -o jsonpath='{.data.admin-token}' | base64 -d | pbcopy
```

macOS 以外では、`pbcopy` の代わりに、`xclip -selection clipboard` などを使います。画面に出して確かめるときは、`| pbcopy` を外します。**画面共有・投影中は、出さないでください。**

### 作り直す (漏れたとき・回の区切り)

古い Secret を消して、作り直し、web を再起動します。以前のトークンは、使えなくなります。

```bash
oc delete secret web-audience -n quarkusdroneshop-demo
./script/factory-demo.sh prepare --site A --apply
oc rollout restart deployment/web -n quarkusdroneshop-demo
```

> トークンは、チャットやドキュメントに貼らず、進行者だけが持ちます。観客の画面には、入力欄がありません。
