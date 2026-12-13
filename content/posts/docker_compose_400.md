---
title: "Docker Compose の 400 エラー：原因と解決策"
date: 2026-05-30
lastmod: 2026-06-14
description: "Docker Composeの設定またはAPIリクエストに誤りがある"
tags: ["Docker Compose"]
errorCode: "400"
service: "Docker Compose"
error_type: "400"
components: ["Compose"]
related_services: ["Docker", "yamllint", "YAML"]
---

## エラーの概要

[Docker](/glossary/docker/) Composeで400[エラー](/glossary/エラー/)が発生する場合、`compose.yml`（または`docker-compose.yml`）の[設定](/glossary/設定/)に問題があるか、[コマンド](/glossary/コマンド/)のオプション指定が誤っている可能性があります。この[エラー](/glossary/エラー/)はCompose自体が[設定ファイル](/glossary/設定ファイル/)を正しくパースできないことを示しており、[設定ファイル](/glossary/設定ファイル/)の[検証](/glossary/検証/)と[コマンド](/glossary/コマンド/)構文の[確認](/glossary/確認/)により、ほぼすべてのケースで解決します。

## 実際のエラーメッセージ例

```
ERROR: The Compose file './docker-compose.yml' is invalid because:
service 'web' has unsupported config option: 'cointainer_name'
```

```json
{
  "error": "Invalid service configuration",
  "message": "service 'db' config has unsupported option: 'envrionment'",
  "code": 400
}
```

```
Error response from daemon: Ports must be expressed as "port" (a number) or "port/protocol" (a string).
```

## よくある原因と解決手順

### 原因1：compose.ymlのYAML構文エラー（インデント・タブ混在）

[YAML](/glossary/yaml/)形式の構文ミスが最も多い原因です。インデント（スペース）の不一致、タブ文字の混在、コロンの後の空白忘れなどが該当します。[YAML](/glossary/yaml/)はインデントに非常に敏感であり、2文字か4文字のスペースで統一する必要があります。タブ文字を使用するとパーサーが正しく解釈できず、400[エラー](/glossary/エラー/)が発生します。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```yaml
version: '3.8'
services:
  web:
    image: nginx:latest
	ports:  # タブ文字が混在している
      - "80:80"
  db:
   image: postgres:13  # インデントが統一されていない（スペース数が異なる）
   environment:
    POSTGRES_PASSWORD: secret
```

**After（修正後）：**

```yaml
version: '3.8'
services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
  db:
    image: postgres:13
    environment:
      POSTGRES_PASSWORD: secret
```

### 原因2：サービス定義の必須キー不足または値の型エラー

serviceセクション内で必須[キー](/glossary/キー/)が欠けている、または値の型が[仕様](/glossary/仕様/)と異なる場合も400[エラー](/glossary/エラー/)になります。例えば、`ports`に文字列を指定すべきところに数値を指定したり、`environment`をリスト形式で記述すべきところに[オブジェクト](/glossary/オブジェクト/)形式で書いたりすると発生します。また、[キー](/glossary/キー/)名のタイプミス（`cointainer_name`など）も認識されず[エラー](/glossary/エラー/)となります。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```yaml
version: '3.8'
services:
  web:
    image: nginx:latest
    ports: 80 8080  # 正しい形式ではない
    environment: NGINX_HOST=localhost NGINX_PORT=8080  # リスト形式で書くべき
    cointainer_name: my_web  # キー名のタイプミス
```

**After（修正後）：**

```yaml
version: '3.8'
services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
      - "8080:8080"
    environment:
      - NGINX_HOST=localhost
      - NGINX_PORT=8080
    container_name: my_web
```

### 原因3：イメージタグまたはレジストリ形式の誤り

[イメージ](/glossary/イメージ/)名の指定形式が不正な場合も400[エラー](/glossary/エラー/)が発生します。[プライベートレジストリ](/glossary/プライベートレジストリ/)を使用する場合、`<registry>/<repository>:<tag>`形式を厳密に守る必要があります。また、無効な[タグ](/glossary/タグ/)やホスト名を含むと、Composeの[バリデーション](/glossary/バリデーション/)に引っかかります。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```yaml
version: '3.8'
services:
  app:
    image: my-app:latest@sha256=abc123  # 無効な形式
  db:
    image: 192.168.1.1:5000/postgres  # ポート番号がない場合がある
```

**After（修正後）：**

```yaml
version: '3.8'
services:
  app:
    image: my-app:latest
  db:
    image: registry.example.com:5000/postgres:13
```

### 原因4：ネットワークまたはボリューム定義の不備

`networks`または`volumes`トップレベルキーで定義されていない[ネットワーク](/glossary/ネットワーク/)・ボリュームを参照すると、400[エラー](/glossary/エラー/)が発生します。サービス内で使用する[ネットワーク](/glossary/ネットワーク/)やボリュームは、必ずcompose.yml内で事前に定義するか、`external: true`で外部[リソース](/glossary/リソース/)として明示する必要があります。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```yaml
version: '3.8'
services:
  web:
    image: nginx:latest
    volumes:
      - app_data:/var/www/html  # app_data が定義されていない
    networks:
      - backend  # backend が定義されていない
```

**After（修正後）：**

```yaml
version: '3.8'
services:
  web:
    image: nginx:latest
    volumes:
      - app_data:/var/www/html
    networks:
      - backend

volumes:
  app_data:
    driver: local

networks:
  backend:
    driver: bridge
```

## Docker Compose固有の注意点

**compose.yml[検証](/glossary/検証/)[コマンド](/glossary/コマンド/)：** `docker compose config` [コマンド](/glossary/コマンド/)を実行することで、[ファイル](/glossary/ファイル/)の妥当性を即座に[確認](/glossary/確認/)できます。この[コマンド](/glossary/コマンド/)は[ファイル](/glossary/ファイル/)をパースして規範化された出力を表示するため、構文[エラー](/glossary/エラー/)を素早く発見できます。

```bash
docker compose -f compose.yml config
```

**[バージョン](/glossary/バージョン/)[互換性](/glossary/互換性/)：** `version`[キー](/glossary/キー/)で指定したCompose[仕様](/glossary/仕様/)の[バージョン](/glossary/バージョン/)が、[インストール](/glossary/インストール/)済みの[Docker](/glossary/docker/) Compose[バージョン](/glossary/バージョン/)で[対応](/glossary/対応/)していない場合も400[エラー](/glossary/エラー/)になります。[デフォルト](/glossary/デフォルト/)は最新安定版を使用することを推奨します。

**[環境変数](/glossary/環境変数/)の[展開](/glossary/展開/)[エラー](/glossary/エラー/)：** `${VARIABLE_NAME}`形式で[環境変数](/glossary/環境変数/)を参照している場合、[変数](/glossary/変数/)が定義されていないと展開時に[エラー](/glossary/エラー/)になる可能性があります。`.env`[ファイル](/glossary/ファイル/)の存在確認と変数定義を必ず[確認](/glossary/確認/)してください。

```bash
docker compose --env-file .env up
```

**Buildコンテキストパスエラー：** `build`セクションで`context`や`dockerfile`を指定する場合、存在しない[パス](/glossary/パス/)を記述すると400[エラー](/glossary/エラー/)が発生します。相対[パス](/glossary/パス/)は`compose.yml`[ファイル](/glossary/ファイル/)の位置を基準として解釈されるため注意が必要です。

## それでも解決しない場合

**[ログ](/glossary/ログ/)出力の詳細化：** `--verbose`フラグを付けて[コマンド](/glossary/コマンド/)を再実行し、より詳細な[エラーメッセージ](/glossary/エラーメッセージ/)を[確認](/glossary/確認/)してください。

```bash
docker compose --verbose up 2>&1 | head -50
```

**[YAML](/glossary/yaml/)[検証](/glossary/検証/)[ツール](/glossary/ツール/)：** [yamllint](https://github.com/adrienverge/yamllint) などのオンライン[YAML](/glossary/yaml/)[検証](/glossary/検証/)[ツール](/glossary/ツール/)やコマンドラインツールを使用して、[ファイル](/glossary/ファイル/)の構文をスタンドアロンで[検証](/glossary/検証/)することも有効です。

```bash
yamllint compose.yml
```

**公式リファレンス[確認](/glossary/確認/)：** [Docker](/glossary/docker/) Composeの公式[ドキュメント](/glossary/ドキュメント/)「[Compose file reference](https://docs.docker.com/compose/compose-file/)」で、使用している[バージョン](/glossary/バージョン/)の[仕様](/glossary/仕様/)を[確認](/glossary/確認/)してください。[キー](/glossary/キー/)名や値の型、必須[キー](/glossary/キー/)が正確に記載されています。

**[GitHub](/glossary/github/) Issuesの[検索](/glossary/検索/)：** 同じ[エラーメッセージ](/glossary/エラーメッセージ/)が記録されているか [Docker Compose GitHub リポジトリ](https://github.com/docker/compose/issues) を[検索](/glossary/検索/)し、既知の問題や回避策がないか[確認](/glossary/確認/)してください。

---

*免責事項：本記事の内容は、執筆時点の公開情報をもとに作成したものです。[ソフトウェア](/glossary/ソフトウェア/)の[仕様](/glossary/仕様/)は予告なく変更されることがあります。最新の情報は各[ツール](/glossary/ツール/)の公式サポートページをご[確認](/glossary/確認/)ください。本記事の情報を利用した結果生じたいかなる損害についても、著者および運営者は責任を負いかねます。*