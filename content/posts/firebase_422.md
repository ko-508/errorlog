---
draft: true
title: "Firebase の 422 エラー：原因と解決策"
date: 2026-05-24
description: "Firebase で 422 エラーが返される場合、HTTP リクエスト自体は正しい形式ですが、送信されたデータが Firebase のセキュリティルールまたは検証ルールを満たしていないことを意味します。"
tags: ["Firebase"]
errorCode: "422"
lastmod: 2026-05-31
service: "Firebase"
error_type: "422"
components: ["Realtime Database", "Cloud Firestore", "Authentication", "Cloud Functions"]
related_services: ["REST API", "JavaScript SDK"]
---

## エラーの概要

Firebase で 422 [エラー](/glossary/エラー/)が返される場合、[HTTP](/glossary/http/) [リクエスト](/glossary/リクエスト/)自体は正しい形式ですが、[送信](/glossary/送信/)されたデータが Firebase のセキュリティルールまたは[検証](/glossary/検証/)ルールを満たしていないことを意味します。Realtime Database、Cloud Firestore、Authentication、Cloud Functions など複数のサービスで発生する可能性があり、[データベース](/glossary/データベース/)のルール違反や[スキーマ](/glossary/スキーマ/)[検証](/glossary/検証/)[エラー](/glossary/エラー/)が主な原因です。

## 実際のエラーメッセージ例

Realtime Database の [REST](/glossary/rest/) [API](/glossary/api/) から返される[エラー](/glossary/エラー/)：

```json
{
  "error": "Permission denied",
  "code": 422,
  "message": "The data written does not comply with the security rules defined in your database"
}
```

Cloud Firestore [SDK](/glossary/sdk/) (JavaScript) での[エラー](/glossary/エラー/)：

```
FirebaseError: [firestore/permission-denied]: Missing or insufficient permissions.
(code: 422)
```

## よくある原因と解決手順

### 原因1：Realtime Database のセキュリティルール違反

なぜ発生するかというと、Firebase Realtime Database では `.write` や `.validate` ルールで書き込み[権限](/glossary/権限/)や[データ形式](/glossary/データ形式/)を厳密に定義しており、これを満たさないデータを[送信](/glossary/送信/)すると 422 [エラー](/glossary/エラー/)が返されます。

**Before（[エラー](/glossary/エラー/)が起きる[設定](/glossary/設定/)）**

```json
{
  "rules": {
    "users": {
      "$uid": {
        ".write": "$uid === auth.uid",
        ".validate": "newData.hasChildren(['name', 'email', 'age'])"
      }
    }
  }
}
```

上記のルール下で、必須[フィールド](/glossary/フィールド/) `age` を含めずにデータを書き込もうとします：

```javascript
firebase.database().ref('users/' + uid).set({
  name: 'Taro',
  email: 'taro@example.com'
  // age フィールドが不足している
});
```

**After（修正後）**

```javascript
firebase.database().ref('users/' + uid).set({
  name: 'Taro',
  email: 'taro@example.com',
  age: 25  // 必須フィールドを追加
});
```

### 原因2：Cloud Firestore のドキュメントスキーマ検証エラー

Firestore でセキュリティルールに `allow write if request.resource.data.keys().hasAll(['requiredField'])` のような[検証](/glossary/検証/)を[設定](/glossary/設定/)している場合、要求される[フィールド](/glossary/フィールド/)が不足していると 422 [エラー](/glossary/エラー/)が返されます。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）**

```yaml
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /products/{document=**} {
      allow write if request.resource.data.keys().hasAll(['name', 'price', 'category']);
    }
  }
}
```

```javascript
await db.collection('products').add({
  name: 'Widget',
  price: 1000
  // category が不足
});
```

**After（修正後）**

```javascript
await db.collection('products').add({
  name: 'Widget',
  price: 1000,
  category: 'Electronics'  // 必須フィールドを追加
});
```

### 原因3：Firebase Authentication の入力値検証エラー

Firebase Authentication では、メールアドレスや[パスワード](/glossary/パスワード/)の形式、長さが[検証](/glossary/検証/)されており、これを満たさないと 422 [エラー](/glossary/エラー/)が返されることがあります。特にカスタム[認証](/glossary/認証/)[トークン](/glossary/トークン/)や弱い[パスワード](/glossary/パスワード/)[設定](/glossary/設定/)で発生します。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）**

```javascript
firebase.auth().createUserWithEmailAndPassword(
  'invalid-email',  // メールアドレスとして不正な形式
  '123'  // パスワードが短すぎる（最小6文字）
).catch(error => console.error(error));
```

**After（修正後）**

```javascript
firebase.auth().createUserWithEmailAndPassword(
  'user@example.com',  // 正しいメールアドレス形式
  'SecurePassword123'  // 最小6文字以上
).catch(error => console.error(error));
```

## ツール固有の注意点

### Realtime Database の REST API 使用時

[REST](/glossary/rest/) [API](/glossary/api/) で直接書き込む場合、`Content-Type: application/json` [ヘッダー](/glossary/ヘッダー/)が正しく[設定](/glossary/設定/)されていないと 422 が返ることがあります。また、`.validate` ルールで `newData.isNumber()` や `newData.isString()` のような[データ型](/glossary/データ型/)[チェック](/glossary/チェック/)が厳密に定義されている場合、型が一致しないデータを[送信](/glossary/送信/)すると即座に[エラー](/glossary/エラー/)が返されます。

```bash
# Before: ヘッダーなしで送信（エラーが出やすい）
curl -X PUT https://<your-project>.firebaseio.com/users/user1.json -d '{"name":"Taro"}'

# After: 正しいヘッダーとデータ型で送信
curl -X PUT https://<your-project>.firebaseio.com/users/user1.json \
  -H "Content-Type: application/json" \
  -d '{"name":"Taro","age":25}'
```

### Cloud Functions でのバリデーション

Cloud Functions から Firestore にデータを書き込む場合、関数内で入力値の[バリデーション](/glossary/バリデーション/)が不十分だと、ルール[検証](/glossary/検証/)で 422 が返されます。関数側で事前に値を[検証](/glossary/検証/)することが重要です。

```javascript
// Before: バリデーションなしで書き込み
exports.createUser = functions.https.onCall(async (data) => {
  await admin.firestore().collection('users').add(data);
});

// After: 事前にバリデーション
exports.createUser = functions.https.onCall(async (data) => {
  if (!data.email || !data.email.includes('@')) {
    throw new functions.https.HttpsError('invalid-argument', 'Invalid email');
  }
  if (!data.name || data.name.length < 2) {
    throw new functions.https.HttpsError('invalid-argument', 'Name too short');
  }
  await admin.firestore().collection('users').add(data);
});
```

## それでも解決しない場合

### デバッグ手順

Firebase Console のセキュリティルールタブでシミュレーター機能を使い、実際の書き込み[リクエスト](/glossary/リクエスト/)を[テスト](/glossary/テスト/)しましょう。ここで「許可」か「拒否」かが明確に表示され、拒否理由も[確認](/glossary/確認/)できます。

ローカル[環境](/glossary/環境/)では Firebase Emulator Suite を起動して、ルール違反の詳細[ログ](/glossary/ログ/)を[確認](/glossary/確認/)します：

```bash
firebase emulators:start --inspect-functions
```

### 確認すべきログ

Cloud Functions の[ログ](/glossary/ログ/)は Google Cloud Console で以下の[パス](/glossary/パス/)で[確認](/glossary/確認/)できます：
- **Cloud Logging** > **ログエクスプローラー** > `resource.type="cloud_function"`

Realtime Database の書き込み失敗[ログ](/glossary/ログ/)は Firebase Console の **Realtime Database** > **ルール** > **シミュレーター** で再現[テスト](/glossary/テスト/)を実施できます。

### 公式ドキュメント参照

- [Realtime Database セキュリティルール](https://firebase.google.com/docs/database/security?hl=ja)
- [Cloud Firestore セキュリティルール](https://firebase.google.com/docs/firestore/security?hl=ja)
- [Firebase Authentication のベストプラクティス](https://firebase.google.com/docs/auth/best-practices?hl=ja)

### コミュニティリソース

Firebase の公式 [GitHub](/glossary/github/) [リポジトリ](/glossary/リポジトリ/)で同様のイシューが報告されていないか[確認](/glossary/確認/)してください：https://github.com/firebase/firebase-js-sdk/issues

Stack Overflow の `firebase` [タグ](/glossary/タグ/)で過去の質問を[検索](/glossary/検索/)することも有効です。特に「422 validation」や「security rules validation error」で[検索](/glossary/検索/)すると、具体的な解決事例が見つかりやすいです。

---

*免責事項：本記事の内容は、執筆時点の公開情報をもとに作成したものです。[ソフトウェア](/glossary/ソフトウェア/)の[仕様](/glossary/仕様/)は予告なく変更されることがあります。最新の情報は各[ツール](/glossary/ツール/)の公式サポートページをご[確認](/glossary/確認/)ください。本記事の情報を利用した結果生じたいかなる損害についても、著者および運営者は責任を負いかねます。*