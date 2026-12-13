---
title: "GitHub API の 500 エラー：原因と解決策"
date: 2026-01-01
description: "GitHub API の 500 Internal Server Error は、GitHub 側の内部で予期しないエラーが起きたことを示します。認証・権限・レート制限の問題では500は返りません。原因は GitHub 側の一時的な障害か、特定のリクエストが毎回踏む不具合かの2系統で、散発か再現かの見極めと x-github-request-id の控えが対処の起点です。"
tags: ["GitHub API"]
errorCode: "500"
lastmod: 2026-07-15
service: "GitHub API"
error_type: "500"
components: ["REST API"]
related_services: ["GitHub REST API", "GitHub GraphQL API", "Octokit"]
trend_incident: false
---

## 冒頭まとめ

[GitHub](/glossary/github/) [API](/glossary/api/) の 500 Internal Server Error は、[リクエスト](/glossary/リクエスト/)の綴りや[認証](/glossary/認証/)の問題ではなく、[GitHub](/glossary/github/) 側の内部で予期しない[エラー](/glossary/エラー/)が起きたことを示す[コード](/glossary/コード/)です。[クライアント](/glossary/クライアント/)側に起因する問題には別の[コード](/glossary/コード/)が割り当てられており（[トークン](/glossary/トークン/)の不備は 401、[レート制限](/glossary/レート制限/)は 403 または 429、不存在や権限不足は 404、入力の[検証](/glossary/検証/)[エラー](/glossary/エラー/)は 422）、これらが500として返ることはありません。原因は2系統に整理できます。第一に、[GitHub](/glossary/github/) 側の一時的な[障害](/glossary/障害/)や内部[エラー](/glossary/エラー/)で、散発的に発生し、同じ[リクエスト](/glossary/リクエスト/)をやり直すと通ります。大半はこちらです。第二に、特定の[リクエスト](/glossary/リクエスト/)が [GitHub](/glossary/github/) 側の[不具合](/glossary/不具合/)を毎回踏んでいるケースで、同じ呼び出しだけが何度でも500になります。

対処もこの2系統で決まります。散発なら、稼働状況の[確認](/glossary/確認/)と、間隔を空けた再試行です。再現するなら、[リクエスト](/glossary/リクエスト/)を最小化して引き金を特定し、応答に必ず含まれる x-github-request-id を添えて報告します。手元の[コード](/glossary/コード/)の[修正](/glossary/修正/)で500が直るのは、この引き金を特定して回避できた場合に限られます。500の調査は「散発か、再現か」の見極めから始めます。

## エラーの概要

[GitHub](/glossary/github/) の [API](/glossary/api/) は、[クライアント](/glossary/クライアント/)側で対処すべき問題を 4xx 系の各[コード](/glossary/コード/)に割り当てる設計です。500 は、その割り当てのどれにも該当しない「[GitHub](/glossary/github/) 内部の予期しない失敗」を意味します。応答から得られる手がかりは多くありませんが、1つだけ確実なものがあります。[GitHub](/glossary/github/) [API](/glossary/api/) のすべての応答には x-github-request-id [ヘッダー](/glossary/ヘッダー/)が含まれます（実測で[確認](/glossary/確認/)できます）。

```bash
$ curl -sI https://api.github.com/repos/<owner>/<repo> | grep -i x-github-request-id
x-github-request-id: C005:2D15D8:A1B83BD:2375C5CD:6A57385F
```

この値は、[GitHub](/glossary/github/) 側の[ログ](/glossary/ログ/)でその[リクエスト](/glossary/リクエスト/)を一意に特定するための参照 [ID](/glossary/id/) です。500が続く場合の報告と調査の起点になるため、失敗した応答のこの[ヘッダー](/glossary/ヘッダー/)を控えておきます。[GraphQL](/glossary/graphql/) [API](/glossary/api/) では、参照 [ID](/glossary/id/) が[エラーメッセージ](/glossary/エラーメッセージ/)の本文中に埋め込まれて返ることがあり、その扱いは [GitHub API の 502 の記事](/posts/github_api_502/)で説明したものと同じです。

## まず最初に：散発か再現かを見極める

500を受け取ったら、[コード](/glossary/コード/)を変更する前に次の3点を[確認](/glossary/確認/)します。

第一に、[GitHub](/glossary/github/) の稼働状況ページ（https://www.githubstatus.com）を確認します。API のインシデントが進行中なら、原因は自分の[リクエスト](/glossary/リクエスト/)ではありません（原因1）。掲載が遅れることもあるため、掲載がないことは[障害](/glossary/障害/)でないことの証明にはなりません。

第二に、同じ[リクエスト](/glossary/リクエスト/)を1回だけ再実行します。通れば散発（原因1）、また500なら再現（原因2）の疑いです。ただし作成・[更新](/glossary/更新/)・[削除](/glossary/削除/)の操作は、応答が届かなかっただけで処理自体は完了している可能性を排除できないため、再実行の前に対象（Issue やコメントなど）が実際に作られていないかを[確認](/glossary/確認/)し、二重実行を避けてください。

第三に、失敗した応答の x-github-request-id と発生時刻を控えます。

## よくある原因と解決手順

### 原因1：GitHub 側の一時的な障害・内部エラー

[GitHub](/glossary/github/) 側の[インフラ](/glossary/インフラ/)に問題が起きている間は、正しい[リクエスト](/glossary/リクエスト/)でも500が返ります。稼働状況ページに該当のインシデントが掲載されていれば、手元での対処はなく、[復旧](/glossary/復旧/)を待って再試行します。短時間に散発的な500が集中する場合も、まずこの系統を疑います。

再試行の設計には、[GitHub](/glossary/github/) 公式の Octokit の retry [プラグイン](/glossary/プラグイン/)の線引きがそのまま使えます。公式の説明のとおり、この[プラグイン](/glossary/プラグイン/)は500を含む[サーバー](/glossary/サーバー/)側[エラー](/glossary/エラー/)を再試行の対象とし（500応答なら最大3回）、400・401・403・404・410・422・451 は再試行しません。つまり [GitHub](/glossary/github/) 公式の[ツール](/glossary/ツール/)においても、500は「待ってやり直す価値がある[コード](/glossary/コード/)」、上記の 4xx は「やり直しても結果が変わらない[コード](/glossary/コード/)」という扱いです。自前で再試行を書く場合もこの線引きに従います。

**Before（間隔なしの固定[リトライ](/glossary/リトライ/)。障害中の [GitHub](/glossary/github/) に負荷をかけ、自分の[レート制限](/glossary/レート制限/)も消費する）：**

```python
import requests

def get_with_retry(url, headers):
    while True:  # 無限に即時リトライ
        r = requests.get(url, headers=headers)
        if r.status_code == 200:
            return r
```

**After（指数[バックオフ](/glossary/バックオフ/)と回数上限。再試行は読み取り系と500系に限定する）：**

```python
import requests
import time

def get_with_retry(url, headers, max_retries=3):
    for attempt in range(max_retries + 1):
        r = requests.get(url, headers=headers)
        if r.status_code < 500:
            return r  # 4xx は再試行しても結果が変わらないため、そのまま返して原因調査へ
        if attempt < max_retries:
            wait = 2 ** attempt  # 1, 2, 4 秒と間隔を広げる
            print(f"HTTP {r.status_code} (request-id: {r.headers.get('x-github-request-id')}), "
                  f"retrying in {wait}s")
            time.sleep(wait)
    return r
```

作成・[更新](/glossary/更新/)・[削除](/glossary/削除/)をこの仕組みに乗せる場合は、再試行の前に対象の存在確認を挟み、二重実行を防ぎます。

### 原因2：特定のリクエストが毎回500になる

稼働状況が正常で、他の[リクエスト](/glossary/リクエスト/)は通るのに、特定の呼び出しだけが何度でも500になる場合は、その[リクエスト](/glossary/リクエスト/)が [GitHub](/glossary/github/) 側の[不具合](/glossary/不具合/)を踏んでいる状態です。[不具合](/glossary/不具合/)そのものは手元で直せませんが、引き金の特定と回避はできます。

やり方は最小化です。失敗する[リクエスト](/glossary/リクエスト/)から、[パラメータ](/glossary/パラメータ/)や[フィールド](/glossary/フィールド/)を1つずつ削って通るかを試し、どの要素が500を引き起こすかを絞り込みます。

**Before（失敗する呼び出しをそのまま繰り[返す](/glossary/返す/)）：**

```bash
curl -i -H "Authorization: Bearer <your-github-token>" \
  "https://api.github.com/repos/<owner>/<repo>/issues?state=all&sort=comments&direction=asc&per_page=100&page=50"
# → 何度実行しても 500
```

**After（要素を削って引き金を特定する）：**

```bash
# パラメータを最小にして通ることを確認
curl -i -H "Authorization: Bearer <your-github-token>" \
  "https://api.github.com/repos/<owner>/<repo>/issues"

# 削ったパラメータを1つずつ戻し、500が再発する要素を特定する
# 特定できたら、その要素を避ける（件数を減らす、並び替えを変える、範囲を分割する）
```

引き金が特定できれば、多くの場合はその要素を避けた形（取得の分割、別の[パラメータ](/glossary/パラメータ/)、別の[エンドポイント](/glossary/エンドポイント/)）で目的を達成できます。要求が重すぎることが引き金の場合、[GitHub](/glossary/github/) は時間切れを 502 として返すことが多く、その場合の分割の考え方は [GitHub API の 502 の記事](/posts/github_api_502/)の原因2と共通です。回避できない場合は、控えておいた x-github-request-id・発生時刻・最小化した[リクエスト](/glossary/リクエスト/)を添えて、[GitHub](/glossary/github/) のコミュニティ（https://github.com/orgs/community/discussions）またはサポート（https://support.github.com）に報告します。参照 [ID](/glossary/id/) があると、[GitHub](/glossary/github/) 側は該当[リクエスト](/glossary/リクエスト/)を内部[ログ](/glossary/ログ/)から直接特定できます。

## 補足：500ではない類似コード

500の原因として語られがちですが、[GitHub](/glossary/github/) の公式仕様では別の[コード](/glossary/コード/)が割り当てられている問題があります。[トークン](/glossary/トークン/)の誤り・失効は 401 Unauthorized（Bad credentials）です（[401 の記事](/posts/github_api_401/)）。[レート制限](/glossary/レート制限/)の超過は 403 または 429 で、x-ratelimit-remaining [ヘッダー](/glossary/ヘッダー/)が 0 になります（[403 の記事](/posts/github_api_403/)、[429 の記事](/posts/github_api_429/)）。[リソース](/glossary/リソース/)が存在しない、または[権限](/glossary/権限/)がない場合は、classic [トークン](/glossary/トークン/)の[スコープ](/glossary/スコープ/)不足を含めて 404 です（[404 の記事](/posts/github_api_404/)）。[リクエスト](/glossary/リクエスト/)本文の[検証](/glossary/検証/)[エラー](/glossary/エラー/)や必須[パラメータ](/glossary/パラメータ/)の不足は 422 です（[400 の記事](/posts/github_api_400/)）。つまり「[JSON](/glossary/json/) の形式が悪いから500」「[レート制限](/glossary/レート制限/)を超えたから500」という説明は [GitHub](/glossary/github/) の[仕様](/glossary/仕様/)に合いません。また、応答の生成が時間内に終わらない場合は 502 や 504 で、特に [GraphQL](/glossary/graphql/) の重い[クエリ](/glossary/クエリ/)の時間切れは 502 として現れます（[502 の記事](/posts/github_api_502/)）。受け取った[コード](/glossary/コード/)がこれらであれば、500の調査ではなく、それぞれの原因の調査に切り替えてください。

## 切り分けの順序

1. 応答の[コード](/glossary/コード/)を[確認](/glossary/確認/)する。401・403・429・404・422・502なら、それぞれの記事の調査に切り替える。
2. 稼働状況ページを[確認](/glossary/確認/)する。インシデント中なら[復旧](/glossary/復旧/)を待って再試行する（原因1）。
3. 同じ[リクエスト](/glossary/リクエスト/)を1回だけ再実行し、散発か再現かを見極める。書き込み系は二重実行の[確認](/glossary/確認/)を先に行う。
4. 散発なら、指数[バックオフ](/glossary/バックオフ/)と回数上限つきの再試行を実装する（原因1）。
5. 再現するなら、[リクエスト](/glossary/リクエスト/)を最小化して引き金を特定し、回避する。回避できなければ x-github-request-id を添えて報告する（原因2）。

## 確認コマンド集

```bash
# 1. 応答のコードと参照 ID を確認
curl -i -H "Authorization: Bearer <your-github-token>" \
  https://api.github.com/repos/<owner>/<repo> 2>&1 | grep -iE "^HTTP|x-github-request-id"

# 2. レート制限の状態を確認（このエンドポイントは利用枠を消費しない）
curl -s -H "Authorization: Bearer <your-github-token>" \
  https://api.github.com/rate_limit

# 3. 認証なしの最小リクエストで疎通を確認（対象が public の場合）
curl -s -o /dev/null -w "%{http_code}\n" https://api.github.com/repos/<owner>/<repo>

# 4. 失敗するリクエストのパラメータを削って最小化し、引き金を特定する
curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer <your-github-token>" \
  "https://api.github.com/repos/<owner>/<repo>/issues"
```

## Editor's Note

原因1の実例として、[GitHub](/glossary/github/) 自身が公開した記録があります（[GitHub availability report: March 2026](https://github.blog/news-insights/company-news/github-availability-report-march-2026/)）。2026年3月3日、18:46 から 20:09 UTC にかけて github.com と [API](/glossary/api/) を含む広い範囲で[可用性](/glossary/可用性/)が[低下](/glossary/低下/)し、公式レポートによればピーク時には [API](/glossary/api/) [リクエスト](/glossary/リクエスト/)の約43%が失敗しました。原因は[ユーザー](/glossary/ユーザー/)[設定](/glossary/設定/)の[キャッシュ](/glossary/キャッシュ/)機構への大量の書き込みで、2月上旬に起きたインシデントと同じ根です。レポートには、この機構への killswitch の追加、[監視](/glossary/監視/)の強化、機構の専用ホストへの分離という再発防止策まで記載されています。執筆時点から4か月前の直近の事例であり、「正しい[リクエスト](/glossary/リクエスト/)でも失敗する時間帯は現実にあり、その間に手元でできるのは待つことと安全な再試行だけ」という原因1の構図をそのまま示しています。[GitHub](/glossary/github/) は月次の[可用性](/glossary/可用性/)レポートでインシデントの原因まで公開しているため、手元の[ログ](/glossary/ログ/)で500が特定の日時に集中していた場合、その日付のレポートで裏が取れることも覚えておくと役に立ちます。

500は応答から得られる手がかりが最も少ない[コード](/glossary/コード/)ですが、やるべきことは「散発か再現か」の見極めと x-github-request-id の控えだけで決まります。手元の[リクエスト](/glossary/リクエスト/)の体裁を疑い始める前に、まず稼働状況と再現性を[確認](/glossary/確認/)することが確実な近道です。

---

*免責事項：本記事の内容は、執筆時点の公開情報をもとに作成したものです。[ソフトウェア](/glossary/ソフトウェア/)の[仕様](/glossary/仕様/)は予告なく変更されることがあります。最新の情報は各[ツール](/glossary/ツール/)の公式サポートページをご[確認](/glossary/確認/)ください。本記事の情報を利用した結果生じたいかなる損害についても、著者および運営者は責任を負いかねます。*