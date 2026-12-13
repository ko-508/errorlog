---
draft: true
title: "Supabase の 422 エラー：原因と解決策"
date: 2026-06-05
description: "リクエストのデータが検証ルールを満たしていない"
tags: ["Supabase"]
errorCode: "422"
service: "Supabase"
error_type: "422"
components: ["Auth"]
related_services: ["JavaScript", "REST API", "SendGrid", "Mailgun", "Gmail"]
---
## エラーの概要

Supabaseの422[エラー](/glossary/エラー/)は「Unprocessable Entity」を意味し、[リクエスト](/glossary/リクエスト/)の構文は正しいものの、[サーバー](/glossary/サーバー/)がデータの[検証](/glossary/検証/)ルール違反を検出したときに発生します。Supabaseの[認証](/glossary/認証/)（Auth）機能では、[パスワード](/glossary/パスワード/)やメールアドレスの形式[チェック](/glossary/チェック/)、カスタムSMTP[設定](/glossary/設定/)の[検証](/glossary/検証/)で特に頻繁に見られます。この[エラー](/glossary/エラー/)が返されると、[ユーザー](/glossary/ユーザー/)[登録](/glossary/登録/)や[パスワード](/glossary/パスワード/)変更などの認証処理が失敗します。

## 実際のエラーメッセージ例

Supabase JavaScript[クライアント](/glossary/クライアント/)から返される[エラーレスポンス](/glossary/エラーレスポンス/)：

```json
{
  "error": "invalid_grant",
  "error_description": "Invalid login credentials",
  "status": 422
}
```

または[REST](/glossary/rest/) [API](/glossary/api/)を直接呼び出した場合：

```json
{
  "code": "422",
  "message": "Validation failed",
  "details": "Password should be at least 6 characters"
}
```

## よくある原因と解決手順

### 原因1：パスワードが最低文字数を満たしていない

Supabaseの[デフォルト設定](/glossary/デフォルト設定/)では、[パスワード](/glossary/パスワード/)は**最低6文字以上**である必要があります。これより短い[パスワード](/glossary/パスワード/)で[ユーザー](/glossary/ユーザー/)[登録](/glossary/登録/)や[パスワード](/glossary/パスワード/)変更を試みると、422[エラー](/glossary/エラー/)が返されます。[ユーザー](/glossary/ユーザー/)入力の[検証](/glossary/検証/)を行わずに[API](/glossary/api/)に[送信](/glossary/送信/)している場合に発生することが多いです。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```javascript
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: '12345'  // 5文字 - 最低要件を満たさない
});

if (error) {
  console.error('422エラー:', error.message);
}
```

**After（修正後）：**

```javascript
const password = 'secure_password_123';  // 6文字以上

if (password.length < 6) {
  console.error('パスワードは最低6文字以上である必要があります');
  return;
}

const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: password
});

if (error) {
  console.error('認証エラー:', error.message);
}
```

### 原因2：メールアドレスの形式が不正

Supabaseは送信前にメールアドレス形式を厳密に[検証](/glossary/検証/)します。スペースが含まれている、@記号が複数ある、[ドメイン](/glossary/ドメイン/)部分が不完全など、[RFC](/glossary/rfc/) 5322[標準](/glossary/標準/)から外れたアドレス形式では422[エラー](/glossary/エラー/)が発生します。[ユーザー](/glossary/ユーザー/)入力を整形せずに[送信](/glossary/送信/)している場合や、テストデータに誤りがある場合に多く見られます。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```javascript
const email = 'user @example.com';  // スペースを含む不正な形式

const { data, error } = await supabase.auth.signUp({
  email: email,
  password: 'secure_password_123'
});

if (error) {
  console.error('422エラー:', error.message);
}
```

**After（修正後）：**

```javascript
const email = 'user@example.com'.trim().toLowerCase();  // 前後のスペース削除と小文字化

const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
if (!emailRegex.test(email)) {
  console.error('メールアドレス形式が不正です');
  return;
}

const { data, error } = await supabase.auth.signUp({
  email: email,
  password: 'secure_password_123'
});

if (error) {
  console.error('認証エラー:', error.message);
}
```

### 原因3：Supabase AuthのカスタムSMTP設定またはメールテンプレート設定に問題がある

Supabase Dashboardでカスタムメールプロバイダー（SendGrid、Mailgun等）を[設定](/glossary/設定/)した場合、認証情報の誤り、[テンプレート](/glossary/テンプレート/)[変数](/glossary/変数/)の不一致、または[メール](/glossary/メール/)送信設定の[検証](/glossary/検証/)ルール違反で422[エラー](/glossary/エラー/)が発生することがあります。特に[環境変数](/glossary/環境変数/)の値が不完全であったり、[テンプレート](/glossary/テンプレート/)内の[変数](/glossary/変数/)が不正な形式である場合に顕著です。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```yaml
# Supabase Authのカスタムメール設定（不正な例）
SMTP_HOST: smtp.gmail.com
SMTP_PORT: 587
SMTP_USER: <incomplete-email>  # 値が不完全
SMTP_PASS: 
# パスワードが空

SMTP_FROM_EMAIL: noreply@example.com
SMTP_FROM_NAME: MyApp

# メールテンプレートの確認漏れ
# パスワードリセットテンプレートに {{ .ConfirmationURL }} が含まれていない
```

**After（修正後）：**

```yaml
# 修正後のカスタムメール設定（正規の例）
SMTP_HOST: smtp.gmail.com
SMTP_PORT: 587
SMTP_USER: your-email@gmail.com
SMTP_PASS: your-app-password  # App PasswordまたはOAuth認証を使用

SMTP_FROM_EMAIL: noreply@example.com
SMTP_FROM_NAME: MyApp

# メールテンプレートの例（確認メールテンプレート）
# メール本文に必須変数 {{ .ConfirmationURL }} を含める
<h1>メール認証</h1>
<p>以下のリンクをクリックして認証を完了してください。</p>
<a href="{{ .ConfirmationURL }}">認証リンク</a>
```

またはJavaScriptで[メール](/glossary/メール/)検証設定を[確認](/glossary/確認/)する場合：

```javascript
// Supabaseクライアント初期化時に認証設定を確認
const supabase = createClient(
  '<your-project-url>',
  '<your-anon-key>',
  {
    auth: {
      autoRefreshToken: true,
      persistSession: true,
      // メールプロバイダーが正しく設定されているか確認
    }
  }
);

// ユーザー登録前にメール設定の妥当性をチェック
const { data, error } = await supabase.auth.signUp({
  email: 'test@example.com',
  password: 'valid_password_123'
  // ここでエラーが返される場合、Dashboard設定を再確認
});
```

## ツール固有の注意点

Supabaseの422[エラー](/glossary/エラー/)は**[プロジェクト](/glossary/プロジェクト/)[設定](/glossary/設定/)の違いで挙動が異なります**。以下の点を[確認](/glossary/確認/)してください。

**Authentication > Providers > [メール](/glossary/メール/)[設定](/glossary/設定/)の[確認](/glossary/確認/)：**
Supabase Dashboardの「Authentication」→「Providers」→「Email」で、以下の項目を[確認](/glossary/確認/)しましょう。
- 「Confirm email」が有効になっている場合、メールアドレス形式の[検証](/glossary/検証/)がより厳密になります。
- 「Double confirm change」を有効にしている場合、[メール](/glossary/メール/)変更時の追加検証が動作します。

**カスタムSMTP vs Supabase[標準](/glossary/標準/)[メール](/glossary/メール/)：**
Supabaseの[標準](/glossary/標準/)[メール](/glossary/メール/)機能を使用している場合、制限が異なります。SendGridやMailgunなどを統合している場合は、各プロバイダー側の[検証](/glossary/検証/)ルールも[確認](/glossary/確認/)が必要です。

**パスワードポリシーの[設定](/glossary/設定/)：**
Supabase Dashboardの「Authentication」→「Policies」で、[パスワード](/glossary/パスワード/)の最小文字数、複雑性要件、有効期限などを[カスタマイズ](/glossary/カスタマイズ/)できます。[デフォルト](/glossary/デフォルト/)より厳しい[設定](/glossary/設定/)にしている場合は、そのルールに合わせた[バリデーション](/glossary/バリデーション/)を[フロントエンド](/glossary/フロントエンド/)に実装してください。

```javascript
// ダッシュボード設定に基づいてバリデーション関数を作成
const validatePassword = (password) => {
  const minLength = 6;  // デフォルト設定
  const hasNumber = /\d/.test(password);
  const hasSpecialChar = /[!@#$%^&*]/.test(password);
  
  if (password.length < minLength) {
    return { valid: false, message: `最低${minLength}文字必要です` };
  }
  // カスタムポリシーに合わせて条件を追加
  return { valid: true };
};
```

## それでも解決しない場合

**Supabase Logsの[確認](/glossary/確認/)：**
Supabase Dashboardの「Logs」セクションで、[リアルタイム](/glossary/リアルタイム/)の[エラーログ](/glossary/エラーログ/)を[確認](/glossary/確認/)できます。`Status: 422`で[フィルタリング](/glossary/フィルタリング/)すると、詳細な[エラーメッセージ](/glossary/エラーメッセージ/)が表示されます。

**[REST](/glossary/rest/) [API](/glossary/api/)での詳細な[デバッグ](/glossary/デバッグ/)：**

```bash
# curlコマンドでメール検証エラーの詳細を確認
curl -X POST 'https://<your-project-ref>.supabase.co/auth/v1/signup' \
  -H 'apikey: <your-anon-key>' \
  -H 'Content-Type: application/json' \
  -d '{
    "email": "test@example.com",
    "password": "short"
  }' \
  -w '\nStatus: %{http_code}\n'

# レスポンスに詳細なエラー理由が含まれます
```

**公式[リソース](/glossary/リソース/)へのアクセス：**
- [Supabase Auth Documentation](https://supabase.com/docs/guides/auth)
- [Supabase メール設定ガイド](https://supabase.com/docs/guides/auth/auth-smtp)
- [Supabase GitHub Issues](https://github.com/supabase/supabase/issues)

[プロジェクト](/glossary/プロジェクト/)[設定](/glossary/設定/)や[API](/glossary/api/)[キー](/glossary/キー/)に関わる部分は、Supabase[サポート](/glossary/サポート/)に直接問い合わせることも有効です。Dashboardの「Help」→「Support」から公式サポートチャネルにアクセスできます。

---

*免責事項：本記事の内容は、執筆時点の公開情報をもとに作成したものです。[ソフトウェア](/glossary/ソフトウェア/)の[仕様](/glossary/仕様/)は予告なく変更されることがあります。最新の情報は各[ツール](/glossary/ツール/)の公式サポートページをご[確認](/glossary/確認/)ください。本記事の情報を利用した結果生じたいかなる損害についても、著者および運営者は責任を負いかねます。*