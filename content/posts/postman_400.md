---
draft: true
title: "Postman の 400 エラー：原因と解決策"
date: 2026-06-16
description: "Postmanから送ったリクエストのパラメータや形式に誤りがある"
tags: ["Postman"]
errorCode: "400"
service: "Postman"
error_type: "400"
components: []
related_services: ["HTTP", "JSON", "API", "URL"]
top_queries:
- 'postman 400 bad request'
---

## エラーの概要

Postmanから[送信](/glossary/送信/)した[HTTP](/glossary/http/)[リクエスト](/glossary/リクエスト/)の[パラメータ](/glossary/パラメータ/)や形式に誤りがある場合、[サーバー](/glossary/サーバー/)は400（Bad Request）[エラー](/glossary/エラー/)を返します。これは[クライアント](/glossary/クライアント/)側の[リクエスト](/glossary/リクエスト/)構成に問題があることを示しており、[JSON](/glossary/json/)ボディの形式破損、Content-Type[ヘッダー](/glossary/ヘッダー/)とボディ内容の不一致、クエリパラメータの不正な文字などが典型的な原因です。Postmanでこの[エラー](/glossary/エラー/)が発生した場合、[リクエスト](/glossary/リクエスト/)内容の詳細確認と[修正](/glossary/修正/)が必要になります。

## 実際のエラーメッセージ例

Postmanのレスポンスパネルに表示される例：

```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Invalid request body",
  "details": "JSON parse error: Unexpected character"
}
```

Postman Consoleに出力される[ログ](/glossary/ログ/)の例：

```
POST http://api.example.com/users
→ Request Headers: Content-Type: application/json
→ Request Body: {"name":"John","age":}
← 400 Bad Request
← Response: {"error":"Invalid JSON format"}
```

## よくある原因と解決手順

### 原因1：JSONボディの形式が壊れている、または必須フィールドが欠けている

[JSON](/glossary/json/)の文法[エラー](/glossary/エラー/)が最も一般的な原因です。括弧の閉じ忘れ、カンマの位置[エラー](/glossary/エラー/)、シングルクォートの使用、必須[キー](/glossary/キー/)の欠落などが該当します。[API](/glossary/api/)[サーバー](/glossary/サーバー/)は[リクエストボディ](/glossary/リクエストボディ/)をパースする際に、形式が正確でないと400[エラー](/glossary/エラー/)で拒否します。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```json
{
  "name": "Yamada Taro",
  "email": "yamada@example.com",
  "age": 30,
  "address": "Tokyo"
}
```
↑ 上記は正しい[JSON](/glossary/json/)に見えますが、[API](/glossary/api/)が`phone`[フィールド](/glossary/フィールド/)を必須としている場合や、Postmanで以下のようなボディを入力しているケースで[エラー](/glossary/エラー/)が発生します：

```json
{
  "name": "Yamada Taro",
  "email": "yamada@example.com",
  "age": 30,
  "address": "Tokyo",
}
```

**After（修正後）：**

```json
{
  "name": "Yamada Taro",
  "email": "yamada@example.com",
  "age": 30,
  "address": "Tokyo",
  "phone": "09012345678"
}
```

Postmanで[修正](/glossary/修正/)するには、Bodyタブを開き、以下の手順を実行してください。

1. Body内の「Code beautifier」または「format」[ボタン](/glossary/ボタン/)を[クリック](/glossary/クリック/)して[JSON](/glossary/json/)形式を自動整形する
2. 右側に表示される「Error」メッセージを[確認](/glossary/確認/)する
3. [API](/glossary/api/)[ドキュメント](/glossary/ドキュメント/)で必須[フィールド](/glossary/フィールド/)を[確認](/glossary/確認/)し、すべて揃っているか[検証](/glossary/検証/)する

### 原因2：Content-Typeヘッダーがボディのデータフォーマットと一致していない

Postmanが[送信](/glossary/送信/)するContent-Type[ヘッダー](/glossary/ヘッダー/)の値が、実際のボディの形式と異なると[サーバー](/glossary/サーバー/)が400[エラー](/glossary/エラー/)を返します。[JSON](/glossary/json/)形式のボディを[送信](/glossary/送信/)する場合はapplication/jsonを指定する必要がありますが、誤ってtext/plainやapplication/x-www-form-urlencodedが[設定](/glossary/設定/)されているケースが多く見られます。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

Postmanの[リクエスト](/glossary/リクエスト/)[設定](/glossary/設定/)：
- Method: [POST](/glossary/post/)
- [URL](/glossary/url/): http://api.example.com/data
- Headers: Content-Type: text/plain
- Body (raw):
```json
{
  "product_id": 12345,
  "quantity": 10
}
```

**After（修正後）：**

Postmanの[リクエスト](/glossary/リクエスト/)[設定](/glossary/設定/)：
- Method: [POST](/glossary/post/)
- [URL](/glossary/url/): http://api.example.com/data
- Headers: Content-Type: application/json
- Body (raw):
```json
{
  "product_id": 12345,
  "quantity": 10
}
```

Postmanで[修正](/glossary/修正/)するには、Headersタブを開き、以下の[対応](/glossary/対応/)を行ってください。

1. Headersタブで「Content-Type」[キー](/glossary/キー/)の値を[確認](/glossary/確認/)する
2. Bodyタブで「raw」を選択している場合、右側のドロップダウンから「[JSON](/glossary/json/)」を選択する
3. ドロップダウン選択でContent-Typeが自動的に application/json に[設定](/glossary/設定/)されることを[確認](/glossary/確認/)する
4. または、Headersタブで手動でContent-Type: application/json に[修正](/glossary/修正/)する

### 原因3：URLのクエリパラメータに不正な文字が含まれている

[URL](/glossary/url/)のクエリパラメータに、スペースや日本語などの[エンコード](/glossary/エンコード/)が必要な文字が含まれている場合、[サーバー](/glossary/サーバー/)が400[エラー](/glossary/エラー/)を返すことがあります。特にPostmanで手動で[URL](/glossary/url/)を入力している場合、[URL](/glossary/url/)[エンコード](/glossary/エンコード/)が自動的に行われないかもしれません。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```
GET http://api.example.com/search?keyword=東京都&sort=新着順
```

上記の[URL](/glossary/url/)は[ブラウザ](/glossary/ブラウザ/)では自動的に[エンコード](/glossary/エンコード/)されますが、Postmanで手動入力した場合、日本語や記号がそのまま[送信](/glossary/送信/)されて400[エラー](/glossary/エラー/)になる可能性があります。

**After（修正後）：**

```
GET http://api.example.com/search?keyword=%E6%9D%B1%E4%BA%AC%E9%83%BD&sort=%E6%96%B0%E7%9D%80%E9%A0%86
```

またはPostmanで以下の方法で安全に[設定](/glossary/設定/)します：

Postmanの[リクエスト](/glossary/リクエスト/)[設定](/glossary/設定/)：
- Method: [GET](/glossary/get/)
- [URL](/glossary/url/): http://api.example.com/search
- Params（タブ）:
  - Key: keyword, Value: 東京都
  - Key: sort, Value: 新着順

Paramsタブを使用することで、Postmanが自動的に[URL](/glossary/url/)[エンコード](/glossary/エンコード/)を行い、正しい形式で[リクエスト](/glossary/リクエスト/)が[送信](/glossary/送信/)されます。

## ツール固有の注意点

Postmanで400[エラー](/glossary/エラー/)が発生した際、以下の[ツール](/glossary/ツール/)固有の[確認](/glossary/確認/)ポイントがあります。

**Postman Consoleの活用**

View [メニュー](/glossary/メニュー/) → Show Postman Console を選択すると、[リクエスト](/glossary/リクエスト/)と[レスポンス](/glossary/レスポンス/)の詳細な[ログ](/glossary/ログ/)が表示されます。ここでは実際に[送信](/glossary/送信/)された[ヘッダー](/glossary/ヘッダー/)、ボディ、クエリパラメータを[確認](/glossary/確認/)できます。[UI](/glossary/ui/)で[設定](/glossary/設定/)した内容と実際に[送信](/glossary/送信/)された内容が異なるかどうかを把握できるため、[デバッグ](/glossary/デバッグ/)が格段に容易になります。

**[環境変数](/glossary/環境変数/)とコレクション[変数](/glossary/変数/)の[確認](/glossary/確認/)**

Postmanで[環境変数](/glossary/環境変数/)やコレクション[変数](/glossary/変数/)を使用している場合、[変数](/glossary/変数/)の値が意図しない形式で解決されていないか[確認](/glossary/確認/)が必要です。例えば、{{api_key}} という[変数](/glossary/変数/)が空文字列に解決された場合、[ヘッダー](/glossary/ヘッダー/)が不完全になり400[エラー](/glossary/エラー/)が発生する可能性があります。左上の「Environments」セクションで変数値を[確認](/glossary/確認/)してください。

**Pre-request Scriptでの自動生成値の[検証](/glossary/検証/)**

Pre-request Scriptで動的にボディや[ヘッダー](/glossary/ヘッダー/)を生成している場合、その[スクリプト](/glossary/スクリプト/)が正確な[JSON](/glossary/json/)や[ヘッダー](/glossary/ヘッダー/)値を生成しているか[確認](/glossary/確認/)してください。JavaScriptの文法[エラー](/glossary/エラー/)があれば、生成される値が不正となり400[エラー](/glossary/エラー/)の原因になります。

## それでも解決しない場合

以下の[デバッグ](/glossary/デバッグ/)手順を実施してください。

**Postman Consoleでの詳細確認**

Postman Consoleを開き、以下の情報を[確認](/glossary/確認/)します：

```
リクエストURL、メソッド、すべてのヘッダー、ボディの完全な内容、サーバーから返されたレスポンスボディの全文を記録してください。
```

**cURL[コマンド](/glossary/コマンド/)での[検証](/glossary/検証/)**

Postmanの[リクエスト](/glossary/リクエスト/)右側にある「</> Code」[ボタン](/glossary/ボタン/)を[クリック](/glossary/クリック/)し、cURL[コマンド](/glossary/コマンド/)をコピーして[ターミナル](/glossary/ターミナル/)で実行してみてください。もし同じ[エラー](/glossary/エラー/)がcURLでも発生すれば、Postmanではなく[リクエスト](/glossary/リクエスト/)自体が不正です。反対に、cURLでは成功する場合、Postman固有の[設定](/glossary/設定/)に問題がある可能性があります。

例：

```bash
curl -X POST http://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Yamada","email":"yamada@example.com"}'
```

**[API](/glossary/api/)[サーバー](/glossary/サーバー/)側の[ログ](/glossary/ログ/)を[確認](/glossary/確認/)**

自社の[API](/glossary/api/)[サーバー](/glossary/サーバー/)である場合、[サーバー](/glossary/サーバー/)側の[エラーログ](/glossary/エラーログ/)を[確認](/glossary/確認/)してください。404や[タイムアウト](/glossary/タイムアウト/)ではなく400[エラー](/glossary/エラー/)であれば、[サーバー](/glossary/サーバー/)が受け取った[リクエスト](/glossary/リクエスト/)の内容についても詳細な[エラーメッセージ](/glossary/エラーメッセージ/)が記録されているはずです。その情報から原因がより明確になります。

**公式[ドキュメント](/glossary/ドキュメント/)の参照**

連携している[API](/glossary/api/)提供者の公式[ドキュメント](/glossary/ドキュメント/)やリファレンスで、[リクエスト](/glossary/リクエスト/)形式の[仕様](/glossary/仕様/)を[確認](/glossary/確認/)してください。必須[フィールド](/glossary/フィールド/)、[データ型](/glossary/データ型/)、許可される値の範囲などが明記されていることが多く、自身の[リクエスト](/glossary/リクエスト/)との差異を特定できます。

---

*免責事項：本記事の内容は、執筆時点の公開情報をもとに作成したものです。[ソフトウェア](/glossary/ソフトウェア/)の[仕様](/glossary/仕様/)は予告なく変更されることがあります。最新の情報は各[ツール](/glossary/ツール/)の公式サポートページをご[確認](/glossary/確認/)ください。本記事の情報を利用した結果生じたいかなる損害についても、著者および運営者は責任を負いかねます。*