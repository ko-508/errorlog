---
title: "Nginx の 413 エラー：原因と解決策"
date: 2026-07-08
description: "Nginx の 413 Request Entity Too Large は、リクエスト本文が client_max_body_size の上限（既定1MB）を超えたときに返されます。ファイルのアップロード失敗の定番原因です。エラーログに記録された実際のバイト数をもとに、適切な場所へ適切な上限を設定して解決します。"
tags: ["Nginx"]
errorCode: "413"
lastmod: 2026-07-08
service: "Nginx"
error_type: "413"
components: ["HTTP Core"]
related_services: []
top_queries:
- '413 request entity too large nginx'
- 'nginx 413'
- 'client_max_body_size'
---

## 冒頭まとめ

Nginx の 413 Request Entity Too Large は、[リクエスト](/glossary/リクエスト/)本文の大きさが `client_max_body_size` の上限を超えたときに返されます。上限の既定値は 1MB と小さいため、[ファイル](/glossary/ファイル/)の[アップロード](/glossary/アップロード/)機能を作ると最初にぶつかりやすい[エラー](/glossary/エラー/)です。対処はほぼ `client_max_body_size` の調整に集約されますが、落とし穴が2つあります。1つは[設定](/glossary/設定/)を書く場所で、より内側（location など）に別の指定があるとそちらが使われるため、書いたのに効かないという状況が起きます。もう1つは Nginx の先にいる[アプリケーション](/glossary/アプリケーション/)側の上限で、Nginx の上限を上げるだけでは足りない場合があります。

必要な上限の値は推測しなくて済みます。Nginx が413を返したとき、[エラーログ](/glossary/エラーログ/)に実際に送られようとした[バイト](/glossary/バイト/)数が記録されるからです。まず[エラーログ](/glossary/エラーログ/)を読み、実測値をもとに上限を決めます。

## エラーの概要

413 は、[リクエスト](/glossary/リクエスト/)の本文（[ファイル](/glossary/ファイル/)の[アップロード](/glossary/アップロード/)内容やフォームの送信内容）が、[サーバー](/glossary/サーバー/)の受け入れ上限を超えたことを示す[コード](/glossary/コード/)です。Nginx では `client_max_body_size` がこの上限を定めており、公式[ドキュメント](/glossary/ドキュメント/)のとおり既定値は 1m（1MB）です。なお、[HTTP](/glossary/http/) の現行仕様（[RFC](/glossary/rfc/) 9110）ではこの[コード](/glossary/コード/)の名称は Content Too Large に改められていますが、Nginx の既定エラーページの文言は「413 Request Entity Too Large」です。

注意すべき点として、公式[ドキュメント](/glossary/ドキュメント/)には、[ブラウザ](/glossary/ブラウザ/)はこの[エラー](/glossary/エラー/)を正しく表示できない場合があるという注記があります。つまり利用者の画面では、413のページが出るとは限らず、[送信](/glossary/送信/)が途中で失敗した・[接続](/glossary/接続/)が切れた、といった413と分からない形で現れることがあります。[アップロード](/glossary/アップロード/)だけが原因不明で失敗するという相談を受けたら、まず[サーバー](/glossary/サーバー/)側の[ログ](/glossary/ログ/)で413が出ていないかを[確認](/glossary/確認/)する価値があります。

[アクセスログ](/glossary/アクセスログ/)（既定の combined 形式）には次のように記録されます。

```
192.168.1.100 - - [08/Jul/2026:11:20:15 +0900] "POST /upload HTTP/1.1" 413 183 "-" "Mozilla/5.0"
```

## まず最初に：エラーログを読む

[アクセスログ](/glossary/アクセスログ/)で413を[確認](/glossary/確認/)したら、同時刻の[エラーログ](/glossary/エラーログ/)を見ます。

```bash
sudo grep "too large" /var/log/nginx/error.log | tail -10
```

`client intended to send too large body: 15728640 bytes` のような行があれば、Nginx 自身が `client_max_body_size` の検査で拒否しています。行末の数字が、実際に送られようとした本文の[バイト](/glossary/バイト/)数です（この例では15MB）。必要な上限をこの実測値から決められるので、原因1・2に進みます。チャンク転送（本文の大きさを事前に知らせない送り方）の場合は `client intended to send too large chunked body` という文言になります。

該当時刻にこの行がない場合、その413は Nginx が返したものではなく、`proxy_pass` 先の[アプリケーション](/glossary/アプリケーション/)が返した413をそのまま中継している可能性が高いです（原因3）。

## よくある原因と解決手順

### 原因1：client_max_body_size が既定の1MBのまま

[設定](/glossary/設定/)のどこにも `client_max_body_size` を書いていない場合、上限は既定の1MBです。1MBを超える[ファイル](/glossary/ファイル/)の[アップロード](/glossary/アップロード/)はすべて413になります。

**Before（既定のままの[設定](/glossary/設定/)）：**

```nginx
server {
    listen 80;
    server_name example.com;

    location /upload {
        proxy_pass http://127.0.0.1:8080;
    }
}
```

**After（[アップロード](/glossary/アップロード/)先にだけ20MBの上限を[設定](/glossary/設定/)）：**

```nginx
server {
    listen 80;
    server_name example.com;

    location /upload {
        client_max_body_size 20m;
        proxy_pass http://127.0.0.1:8080;
    }
}
```

上限の値は、[エラーログ](/glossary/エラーログ/)に記録された実測の[バイト](/glossary/バイト/)数と、想定する最大[ファイルサイズ](/glossary/ファイルサイズ/)から決めます。サイト全体ではなく、必要な location だけ上げるのが安全です。なお `client_max_body_size 0;` で検査自体を無効にできますが、上限がなくなるため、値を決めて[設定](/glossary/設定/)するほうが確実です。

設定後は文法確認をしてから反映します。

```bash
sudo nginx -t && sudo systemctl reload nginx
```

### 原因2：設定した場所が違う・内側の指定に上書きされている

`client_max_body_size` は http・server・location の3か所に書けます。同じ指定が複数の場所にある場合、[リクエスト](/glossary/リクエスト/)に対してより内側の指定が使われます。http ブロックで大きな値を[設定](/glossary/設定/)していても、該当の server や location に小さい指定が残っていれば、そちらが効きます。[設定ファイル](/glossary/設定ファイル/)が include で分割されていると、この見落としが起きやすくなります。

書いたはずなのに効かないときは、実際に読み込まれている[設定](/glossary/設定/)の全体を[確認](/glossary/確認/)します。

```bash
sudo nginx -T | grep -n "client_max_body_size"
```

出力されたすべての指定と、その場所（どの server・どの location か）を[確認](/glossary/確認/)し、対象[リクエスト](/glossary/リクエスト/)を[処理](/glossary/処理/)するブロックに意図した値が届いているかを確かめてください。もう1つの見落としが、[設定](/glossary/設定/)を反映していないケースです。編集後に `sudo systemctl reload nginx` を実行したか、また `nginx -t` が成功しているか（文法[エラー](/glossary/エラー/)があると古い[設定](/glossary/設定/)のまま動き続けます）を[確認](/glossary/確認/)します。

### 原因3：上流アプリケーション側の上限を超えている

Nginx をリバースプロキシとして使っている場合、Nginx の検査を通っても、その先の[アプリケーション](/glossary/アプリケーション/)自身の受け入れ上限で拒否されることがあります。[アプリケーション](/glossary/アプリケーション/)が413を返した場合、既定ではそのまま[クライアント](/glossary/クライアント/)に中継されます（`proxy_intercept_errors` の既定は off）。

見分け方は原因1・2と同じで、Nginx の[エラーログ](/glossary/エラーログ/)です。`client intended to send too large body` の行がないのに413が返っているなら、発生源は上流です。この場合、`client_max_body_size` をいくら上げても解決しません。対処する場所は上流[アプリケーション](/glossary/アプリケーション/)の[設定](/glossary/設定/)で、[アップロード](/glossary/アップロード/)上限にあたる項目は[フレームワーク](/glossary/フレームワーク/)や[アプリケーション](/glossary/アプリケーション/)ごとに異なるため、使っている[アプリケーション](/glossary/アプリケーション/)の公式[ドキュメント](/glossary/ドキュメント/)で[確認](/glossary/確認/)してください。

逆に、上流の上限を上げたのに413が続く場合は、手前の Nginx の `client_max_body_size` が小さいままというケースが典型です。経路上のすべての段階（Nginx が多段になっていれば各段）に、それぞれ上限があることを前提に[確認](/glossary/確認/)します。

## 切り分けの順序

1. [アクセスログ](/glossary/アクセスログ/)で対象[リクエスト](/glossary/リクエスト/)の[コード](/glossary/コード/)が413であることを[確認](/glossary/確認/)する。
2. [エラーログ](/glossary/エラーログ/)を見る。`too large body` の行があれば Nginx 自身の拒否で、記録された[バイト](/glossary/バイト/)数が必要サイズの実測値になる。行がなければ上流由来（原因3）。
3. Nginx 自身の拒否なら、`nginx -T` で `client_max_body_size` の指定箇所をすべて洗い出し、対象[リクエスト](/glossary/リクエスト/)を[処理](/glossary/処理/)するブロックに効いている値を特定する（原因1・2）。
4. 適切な場所に適切な値を[設定](/glossary/設定/)し、`nginx -t` で文法確認のうえ反映する。再度[アップロード](/glossary/アップロード/)して、[エラーログ](/glossary/エラーログ/)の `too large body` が消えたことを[確認](/glossary/確認/)する。

## 確認コマンド集

```bash
# 1. アクセスログの 413 の傾向を確認
sudo grep " 413 " /var/log/nginx/access.log | tail -20

# 2. エラーログから本文サイズ超過の行を抽出（実際のバイト数が分かる）
sudo grep "too large" /var/log/nginx/error.log | tail -10

# 3. 有効な設定全体から client_max_body_size の指定箇所を洗い出す
sudo nginx -T | grep -n "client_max_body_size"

# 4. 上限超過を再現して確認（10MBのテストファイルを送信）
dd if=/dev/zero of=/tmp/test10m.bin bs=1M count=10
curl -o /dev/null -s -w "%{http_code}\n" -F "file=@/tmp/test10m.bin" http://localhost/upload

# 5. 設定の文法確認とリロード
sudo nginx -t && sudo systemctl reload nginx
```

## Editor's Note

手前の上限と奥の上限が別々に存在することを示す実例として、Atlassian の公開課題管理システムへの報告があります（[CONFSERVER-52301](https://jira.atlassian.com/browse/CONFSERVER-52301)、2017年）。Confluence（社内向けの情報共有[ツール](/glossary/ツール/)）を Nginx のリバースプロキシ経由で使う構成で、Nginx が既定の1MBのままだと、Confluence 側で[設定](/glossary/設定/)した[添付](/glossary/添付/)[ファイル](/glossary/ファイル/)の上限より小さい[ファイル](/glossary/ファイル/)でも413で失敗する、という内容です。報告では、Nginx の `client_max_body_size` を Confluence 側の添付上限と揃えるべきこと、揃えれば上限超過時に Confluence 自身の分かりやすい[エラー](/glossary/エラー/)表示が機能することが指摘されています。また、[添付](/glossary/添付/)[ファイル](/glossary/ファイル/)だけでなくページ編集の[通信](/glossary/通信/)でも、既定の1MBでは足りず413になる場合があることも記録されています。2017年の報告と古いものですが、`client_max_body_size` の[仕様](/glossary/仕様/)（既定1MB、超過で413）は現行の公式[ドキュメント](/glossary/ドキュメント/)と変わっていません。

413の対処は一見「上限を上げるだけ」ですが、実際には、どこの上限に当たったのかを特定することが本題です。[エラーログ](/glossary/エラーログ/)の実測[バイト](/glossary/バイト/)数と `nginx -T` の洗い出しを使えば、推測に頼らずに特定できます。

---

*免責事項：本記事の内容は、執筆時点の公開情報をもとに作成したものです。[ソフトウェア](/glossary/ソフトウェア/)の[仕様](/glossary/仕様/)は予告なく変更されることがあります。最新の情報は各[ツール](/glossary/ツール/)の公式サポートページをご[確認](/glossary/確認/)ください。本記事の情報を利用した結果生じたいかなる損害についても、著者および運営者は責任を負いかねます。*