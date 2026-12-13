---
draft: true
title: "Vercel の 404 エラー：原因と解決策"
date: 2026-06-07
description: "指定したデプロイメントまたはリソースが見つからない"
tags: ["Vercel"]
errorCode: "404"
service: "Vercel"
error_type: "404"
components: []
related_services: ["CLI", "Dashboard", "vercel.json"]
trend_incident: true
---
## エラーの概要

Vercel の 404 [エラー](/glossary/エラー/)は、指定したデプロイメント（[本番環境](/glossary/本番環境/)）または[リソース](/glossary/リソース/)が[サーバー](/glossary/サーバー/)で見つからないことを示します。単なるページが存在しないというだけでなく、デプロイメント自体が[削除](/glossary/削除/)されていたり、ルーティング[設定](/glossary/設定/)の誤りで意図した[ファイル](/glossary/ファイル/)に到達できていない場合も含まれます。Vercel [環境](/glossary/環境/)では、[設定ファイル](/glossary/設定ファイル/)の記述ミスや古いデプロイメント [URL](/glossary/url/) へのアクセスが、この問題の主な原因となります。

## 実際のエラーメッセージ例

**[ブラウザ](/glossary/ブラウザ/)で表示される場合：**

```
404 - NOT_FOUND
This page could not be found

The resource might have been removed or you might have mistyped the url.
```

**[API](/glossary/api/) [レスポンス](/glossary/レスポンス/)の場合：**

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "The deployment could not be found",
    "status": 404
  }
}
```

**[CLI](/glossary/cli/) から削除済みデプロイメントにアクセスした場合：**

```bash
Error: Deployment not found. The deployment <deployment-id> does not exist or has been removed.
```

## よくある原因と解決手順

### 原因1：デプロイメント URL が古いか誤っている

Vercel で[プロジェクト](/glossary/プロジェクト/)を[更新](/glossary/更新/)・再[デプロイ](/glossary/デプロイ/)したり、[本番環境](/glossary/本番環境/)の[ドメイン](/glossary/ドメイン/)を変更したりすると、以前のデプロイメント [URL](/glossary/url/) は自動的に無効化されます。[ブラウザ](/glossary/ブラウザ/)のブックマークや[スクリプト](/glossary/スクリプト/)に古い [URL](/glossary/url/) が残っていると、404 [エラー](/glossary/エラー/)が発生します。また、手動で [URL](/glossary/url/) を入力する際の誤字も考えられます。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```javascript
// デプロイメント後、古いURLにアクセスしている
const API_URL = "https://my-project-abc123.vercel.app/api/users";

fetch(API_URL)
  .then(response => response.json())
  .catch(error => console.error('エラー:', error));
```

**After（修正後）：**

```javascript
// Vercel Dashboard で確認した最新のデプロイメント URL を使用
const API_URL = "https://my-project-xyz789.vercel.app/api/users";

fetch(API_URL)
  .then(response => response.json())
  .catch(error => console.error('エラー:', error));
```

**確認方法：**

```bash
# CLI で最新のデプロイメントを確認
vercel ls

# 出力例：
# my-project    Production    https://my-project-xyz789.vercel.app  Ready
```

Vercel Dashboard の「Deployments」タブを開き、最新のデプロイメント [URL](/glossary/url/) を[確認](/glossary/確認/)してください。Production [環境](/glossary/環境/)と Preview [環境](/glossary/環境/)で異なる [URL](/glossary/url/) が割り当てられていることに注意してください。

### 原因2：削除されたデプロイメントにアクセスしている

Vercel では、古いデプロイメントは一定期間後に自動削除されたり、[ユーザー](/glossary/ユーザー/)が手動で[削除](/glossary/削除/)したりします。削除済みのデプロイメント [ID](/glossary/id/) を直接指定してアクセスすると、404 [エラー](/glossary/エラー/)が返されます。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```bash
# 3ヶ月前にデプロイした、既に削除されたデプロイメントにアクセス
curl https://my-project-old-deploy-abc.vercel.app/api/data

# レスポンス：
# {"error":{"code":"NOT_FOUND","message":"Deployment not found"}}
```

**After（修正後）：**

```bash
# 現在の本番デプロイメント URL でアクセス
curl https://my-project.vercel.app/api/data

# または、環境変数で URL を管理する
export VERCEL_URL="my-project.vercel.app"
curl https://$VERCEL_URL/api/data
```

デプロイメント保持期間を[確認](/glossary/確認/)するには、Vercel の[アカウント](/glossary/アカウント/)[設定](/glossary/設定/)で「Retention」を参照してください。Production デプロイメントは最新のものが保持されますが、Preview デプロイメントは[プロジェクト](/glossary/プロジェクト/)[設定](/glossary/設定/)で期間を指定できます。

### 原因3：vercel.json のリライト・リダイレクト設定が間違っている

vercel.json でルーティング[設定](/glossary/設定/)を誤ると、存在する[ファイル](/glossary/ファイル/)にもアクセスできなくなります。正規表現のパターンマッチングに失敗したり、宛先[パス](/glossary/パス/)を誤指定したりすると、すべての[リクエスト](/glossary/リクエスト/)が 404 で返されることもあります。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```json
{
  "rewrites": [
    {
      "source": "/api/(.*)",
      "destination": "/api/handlers/$1.js"
    }
  ]
}
```

このとき、実際の[ファイル](/glossary/ファイル/)構造が異なる場合（例：`/api/handlers/` [ディレクトリ](/glossary/ディレクトリ/)が存在しない、[ファイル](/glossary/ファイル/)[拡張子](/glossary/拡張子/)が `.ts` など）、マッチした[リクエスト](/glossary/リクエスト/)が行き先[ファイル](/glossary/ファイル/)を見つけられず、404 になります。

**After（修正後）：**

```json
{
  "rewrites": [
    {
      "source": "/api/(.*)",
      "destination": "/api/$1"
    },
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

[ファイル](/glossary/ファイル/)構造をあらかじめ[確認](/glossary/確認/)し、リライト・リダイレクトの[パターン](/glossary/パターン/)が実際のファイルパスと一致するか[検証](/glossary/検証/)してください。Vercel では、`source` と `destination` の対応関係を厳密に[チェック](/glossary/チェック/)します。SPA（単一ページアプリケーション）の場合、すべてのルートを `index.html` にリライトする[設定](/glossary/設定/)が必須です。

## ツール固有の注意点

**Production デプロイメント vs Preview デプロイメント：**

Vercel では、メインブランチへの[プッシュ](/glossary/プッシュ/)で Production デプロイメントが生成され、[プルリクエスト](/glossary/プルリクエスト/)ごとに Preview デプロイメントが作成されます。Preview [URL](/glossary/url/) は PR が閉じられると[削除](/glossary/削除/)されるため、古い PR の [URL](/glossary/url/) にアクセスすると 404 になります。[本番環境](/glossary/本番環境/)には必ず Production [URL](/glossary/url/) を使用してください。

**[環境変数](/glossary/環境変数/)と動的 [URL](/glossary/url/) の扱い：**

Vercel の[環境変数](/glossary/環境変数/) `VERCEL_URL` を使用すれば、デプロイメント [URL](/glossary/url/) を動的に参照できます。これにより、[コード](/glossary/コード/)内にハードコードされた [URL](/glossary/url/) を避けられます。

```javascript
const baseUrl = process.env.VERCEL_URL 
  ? `https://${process.env.VERCEL_URL}`
  : 'http://localhost:3000';

fetch(`${baseUrl}/api/users`)
  .then(response => response.json());
```

**カスタムドメイン設定時の注意：**

カスタムドメインを[設定](/glossary/設定/)している場合、[DNS](/glossary/dns/)（[ドメイン](/glossary/ドメイン/)名と[サーバー](/glossary/サーバー/)を[対応](/glossary/対応/)させるシステム）[設定](/glossary/設定/)の反映に時間がかかることがあります。設定直後は 404 が返される可能性があるため、30 分～1 時間待機してから再アクセスしてください。Vercel Dashboard の「Domains」セクションで「Verified」ステータスが表示されるまで待つことをお勧めします。

## それでも解決しない場合

**デプロイメントログの[確認](/glossary/確認/)：**

```bash
# ビルドログと実行ログを確認
vercel logs <deployment-url> --follow

# 出力例：
# > vercel deploy
# > Deployment complete. URL: https://my-project-xyz.vercel.app
```

**ローカル[環境](/glossary/環境/)での動作確認：**

```bash
# Vercel CLI でローカル実行
vercel dev

# ブラウザで http://localhost:3000 にアクセスし、同じリクエストを試す
```

**vercel.json の[検証](/glossary/検証/)：**

[JSON](/glossary/json/) の文法[エラー](/glossary/エラー/)がないか[確認](/glossary/確認/)してください。Vercel では[デプロイ](/glossary/デプロイ/)時に [JSON](/glossary/json/) [バリデーション](/glossary/バリデーション/)を行い、[エラー](/glossary/エラー/)があるとビルドが失敗します。

**公式[ドキュメント](/glossary/ドキュメント/)の[確認](/glossary/確認/)：**

- [Vercel Routing Documentation](https://vercel.com/docs/concepts/projects/project-configuration)
- [Rewrites and Redirects](https://vercel.com/docs/concepts/next.js/rewrites)
- [Deployments API Reference](https://vercel.com/docs/rest-api/endpoints#list-deployments)

[GitHub](/glossary/github/) や Vercel のコミュニティフォーラムで同様の事例が報告されていないか[検索](/glossary/検索/)することも有効です。問題が解決しない場合は、Vercel サポートチケットを作成し、デプロイメント [ID](/glossary/id/) と詳細な[エラーメッセージ](/glossary/エラーメッセージ/)を[添付](/glossary/添付/)してください。

---

*免責事項：本記事の内容は、執筆時点の公開情報をもとに作成したものです。[ソフトウェア](/glossary/ソフトウェア/)の[仕様](/glossary/仕様/)は予告なく変更されることがあります。最新の情報は各[ツール](/glossary/ツール/)の公式サポートページをご[確認](/glossary/確認/)ください。本記事の情報を利用した結果生じたいかなる損害についても、著者および運営者は責任を負いかねます。*