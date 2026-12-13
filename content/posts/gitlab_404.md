---
title: "GitLab の 404 エラー：原因と解決策"
date: 2026-06-13
description: "指定したリポジトリ・MR・リソースが見つからない"
tags: ["GitLab"]
errorCode: "404"
service: "GitLab"
error_type: "404"
components: ["REST API"]
related_services: ["curl", "Python requests"]
lastmod: 2026-06-14
top_queries:
- 'gitlab 404'
---

## エラーの概要

GitLabの404[エラー](/glossary/エラー/)は、指定した[プロジェクト](/glossary/プロジェクト/)・マージリクエスト・[ファイル](/glossary/ファイル/)などの[リソース](/glossary/リソース/)が見つからないことを意味します。[API](/glossary/api/)呼び出しやWebUIでのアクセス時に発生し、[プロジェクト](/glossary/プロジェクト/)の存在確認、[アクセス権限](/glossary/アクセス権限/)、リソースパスの誤入力などが主な原因です。[プロジェクト](/glossary/プロジェクト/)が[削除](/glossary/削除/)された、[URL](/glossary/url/)エンコーディングが正しくない、[トークン](/glossary/トークン/)の[権限](/glossary/権限/)が不足している場合にも表示されます。

## 実際のエラーメッセージ例

**GitLab [API](/glossary/api/)経由での[レスポンス](/glossary/レスポンス/)：**

```json
{
  "message": "404 Not Found"
}
```

**curl[コマンド](/glossary/コマンド/)での出力：**

```bash
$ curl -H "PRIVATE-TOKEN: <your-token>" "https://gitlab.com/api/v4/projects/wrong-namespace%2Fproject-name"
{"message":"404 Not Found"}
```

**WebUIでの[ブラウザ](/glossary/ブラウザ/)表示：**

```
404 Not Found

The page you're looking for could not be found.
```

**Python requests [ライブラリ](/glossary/ライブラリ/)での[エラー](/glossary/エラー/)：**

```python
import requests
response = requests.get(
    "https://gitlab.com/api/v4/projects/invalid-path",
    headers={"PRIVATE-TOKEN": "<your-token>"}
)
print(response.status_code)  # 404
```

## よくある原因と解決手順

### 原因1：プロジェクトIDまたはパスの誤入力

GitLab [API](/glossary/api/)の[プロジェクト](/glossary/プロジェクト/)指定時に、数字の[プロジェクト](/glossary/プロジェクト/)[ID](/glossary/id/)、または[URL](/glossary/url/)形式の `namespace/project-name` を使用します。[パス](/glossary/パス/)に特殊文字やスペースが含まれる場合は、[URL](/glossary/url/)エンコーディングが必須です。スラッシュ（`/`）は `%2F` に[エンコード](/glossary/エンコード/)する必要があります。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```bash
# スラッシュがエンコードされていない
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/my-group/my-project/repository/commits"

# 結果：404 Not Found
```

**After（修正後）：**

```bash
# スラッシュをURLエンコードする（%2F）
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/my-group%2Fmy-project/repository/commits"

# または数字のプロジェクトIDを使用
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/12345/repository/commits"
```

### 原因2：トークンの権限不足またはプロジェクトへのアクセス権限がない

プライベートプロジェクトへのアクセスには、適切な[権限](/glossary/権限/)を持つ[トークン](/glossary/トークン/)が必要です。[トークン](/glossary/トークン/)が存在しない、有効期限が切れている、または該当[プロジェクト](/glossary/プロジェクト/)への[アクセス権限](/glossary/アクセス権限/)がないメンバーが使用している場合、404が返されます。GitLabは[セキュリティ](/glossary/セキュリティ/)の観点から、[権限](/glossary/権限/)がない[リソース](/glossary/リソース/)を404で返すため、403（Forbidden）と区別されません。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```python
import requests

# 有効期限切れのトークンを使用
headers = {"PRIVATE-TOKEN": "glpat-xxxxxxxxxxxx"}
response = requests.get(
    "https://gitlab.example.com/api/v4/projects/sensitive-project",
    headers=headers
)
# 404 Not Found が返される
print(response.status_code)
```

**After（修正後）：**

```python
import requests
import os

# 環境変数から有効なトークンを取得
token = os.environ.get("GITLAB_TOKEN")
if not token:
    raise ValueError("GITLAB_TOKEN is not set")

headers = {"PRIVATE-TOKEN": token}
response = requests.get(
    "https://gitlab.example.com/api/v4/projects/sensitive-project",
    headers=headers
)

if response.status_code == 404:
    print("プロジェクトが見つからないか、アクセス権限がありません")
elif response.status_code == 200:
    print("成功")
```

### 原因3：プロジェクトが削除された、または名前空間が変更された

[プロジェクト](/glossary/プロジェクト/)が[削除](/glossary/削除/)された場合、その[URL](/glossary/url/)にアクセスすると404が返されます。また、グループや[ユーザー](/glossary/ユーザー/)の名前空間が変更された場合、古い[パス](/glossary/パス/)でのアクセスも404になります。[プロジェクト](/glossary/プロジェクト/)が転送（移動）された場合、古い[URL](/glossary/url/)から新しい[URL](/glossary/url/)へのリダイレクトが[設定](/glossary/設定/)されていないと404が表示されます。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```bash
# 旧いプロジェクトパスでアクセス（名前空間が変更済み）
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/old-team%2Fproject-name"

# 404 Not Found
```

**After（修正後）：**

```bash
# 新しいプロジェクトパスでアクセス
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/new-team%2Fproject-name"

# または、プロジェクトの詳細情報を確認して実際のパスを確認
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects" | jq '.[] | select(.name=="project-name")'
```

### 原因4：マージリクエストやイシューのIDが存在しない

[プロジェクト](/glossary/プロジェクト/)内の特定マージリクエスト、イシュー、パイプラインなどの[ID](/glossary/id/)が存在しない場合、404が返されます。[プロジェクト](/glossary/プロジェクト/)[ID](/glossary/id/)は正しいが[リソース](/glossary/リソース/)[ID](/glossary/id/)が誤っている、または[削除](/glossary/削除/)されている状況です。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```bash
# マージリクエストID 999 が存在しない
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/12345/merge_requests/999"

# 404 Not Found
```

**After（修正後）：**

```bash
# プロジェクト内のすべてのマージリクエストをリストして確認
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/12345/merge_requests" | jq '.[] | {id, title}'

# 正しいIDでアクセス
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/12345/merge_requests/42"
```

### 原因5：ファイルパスが間違っている、またはブランチが削除されている

[リポジトリ](/glossary/リポジトリ/)内の[ファイル](/glossary/ファイル/)にアクセスする際、ファイルパスや[ブランチ](/glossary/ブランチ/)名が誤っている場合に404が返されます。特定[ブランチ](/glossary/ブランチ/)が[削除](/glossary/削除/)されている、[ファイル](/glossary/ファイル/)が移動された、[パス](/glossary/パス/)の大文字小文字が一致していない場合も対象です。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```bash
# 削除済みブランチ "feature-old" からファイルを取得
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/12345/repository/files/src%2Fmain.py?ref=feature-old"

# 404 Not Found
```

**After（修正後）：**

```bash
# 存在するブランチを確認
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/12345/repository/branches" | jq '.[] | .name'

# 正しいブランチでアクセス
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.com/api/v4/projects/12345/repository/files/src%2Fmain.py?ref=main"
```

## ツール固有の注意点

**GitLab [API](/glossary/api/)固有の問題：**

GitLab [API](/glossary/api/)では[リソース](/glossary/リソース/)所有者の[権限](/glossary/権限/)がない場合、[セキュリティ](/glossary/セキュリティ/)上の理由から404を返します。つまり、403（Forbidden）ではなく404が表示されるため、「[リソース](/glossary/リソース/)がない」のか「[権限](/glossary/権限/)がない」のか区別が難しくなります。WebUIで同じ[プロジェクト](/glossary/プロジェクト/)にアクセスできるか[確認](/glossary/確認/)することが有効です。

**グループ・サブグループ間での[パス](/glossary/パス/)変更：**

グループやサブグループの構造が変わった場合、[API](/glossary/api/)呼び出しの[パス](/glossary/パス/)も[対応](/glossary/対応/)する必要があります。`/groups/<id>` と `/groups/<path>` の両形式が[サポート](/glossary/サポート/)されていますが、パスベースでアクセスする場合は完全な階層[パス](/glossary/パス/)が必須です。

**Self-hosted GitLab での[URL](/glossary/url/)[確認](/glossary/確認/)：**

オンプレミスGitLab[環境](/glossary/環境/)では、WebUIで[確認](/glossary/確認/)した[URL](/glossary/url/)と[API](/glossary/api/) [エンドポイント](/glossary/エンドポイント/)のベース[URL](/glossary/url/)が一致しているか[確認](/glossary/確認/)します。リバースプロキシや[ロードバランサー](/glossary/ロードバランサー/)経由でアクセスしている場合、`gitlab.yml` の `external_url` [設定](/glossary/設定/)が正確か[検証](/glossary/検証/)が必要です。

**Legacy [API](/glossary/api/) vs [GraphQL](/glossary/graphql/)：**

GitLab [REST](/glossary/rest/) [API](/glossary/api/)と[GraphQL](/glossary/graphql/) [API](/glossary/api/)では、[リソース](/glossary/リソース/)の指定方法が異なります。特にマージリクエストやパイプラインでは[プロジェクト](/glossary/プロジェクト/)[ID](/glossary/id/)が必須の場合があり、プロジェクトパスだけでは404になることがあります。

## それでも解決しない場合

**[確認](/glossary/確認/)すべき[ログ](/glossary/ログ/)の場所：**

GitLab[管理者権限](/glossary/管理者権限/)がある場合は、管理画面の「[ログ](/glossary/ログ/)」セクションで詳細な[アクセスログ](/glossary/アクセスログ/)を[確認](/glossary/確認/)します。また、自身のGitLab[インスタンス](/glossary/インスタンス/)へのアクセス履歴は、WebUI右上のプロフィール > 「Last activity」で時系列確認できます。

**デバッグコマンド：**

```bash
# トークンの権限を確認
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.example.com/api/v4/user"

# プロジェクト一覧を取得（アクセス可能なもの）
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.example.com/api/v4/projects?pagination=keyset&per_page=100"

# 特定プロジェクトの詳細情報を確認
curl -H "PRIVATE-TOKEN: <your-token>" \
  "https://gitlab.example.com/api/v4/projects/<project-id>"
```

**公式[ドキュメント](/glossary/ドキュメント/)参照：**

- GitLab [API](/glossary/api/) [ドキュメント](/glossary/ドキュメント/)：`https://docs.gitlab.com/ee/api/`
- [プロジェクト](/glossary/プロジェクト/)[API](/glossary/api/)：`https://docs.gitlab.com/ee/api/projects.html`
- [トークン](/glossary/トークン/)管理：`https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html`

**コミュニティリソース：**

GitLab公式フォーラム（`https://forum.gitlab.com`）や[GitHub](/glossary/github/) Issues（GitLab Runnerなどのオープンソースコンポーネントの場合）でも同様の問題が報告されていないか[検索](/glossary/検索/)してみてください。特に「404」「Not Found」「[API](/glossary/api/)」を組み合わせた[キーワード](/glossary/キーワード/)[検索](/glossary/検索/)が有効です。

---

*免責事項：本記事の内容は、執筆時点の公開情報をもとに作成したものです。[ソフトウェア](/glossary/ソフトウェア/)の[仕様](/glossary/仕様/)は予告なく変更されることがあります。最新の情報は各[ツール](/glossary/ツール/)の公式サポートページをご[確認](/glossary/確認/)ください。本記事の情報を利用した結果生じたいかなる損害についても、著者および運営者は責任を負いかねます。*