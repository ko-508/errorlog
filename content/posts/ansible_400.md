---
draft: true
title: "Ansible の 400 エラー：原因と解決策"
date: "2026-06-10"
description: "AnsibleがターゲットAPIまたはモジュールに送るリクエストの形式が正しくない"
tags: ["Ansible"]
errorCode: "400"
lastmod: "2026-06-10"
service: "Ansible"
error_type: "400"
components: []
related_services: []
---
## エラーの概要

Ansible 400[エラー](/glossary/エラー/)は、ターゲットノードの[API](/glossary/api/)または[モジュール](/glossary/モジュール/)に送られる[リクエスト](/glossary/リクエスト/)の形式が正しくないことを示しています。主にPlaybookの[タスク](/glossary/タスク/)定義における[パラメータ](/glossary/パラメータ/)指定の誤り、[YAML](/glossary/yaml/)[ファイル](/glossary/ファイル/)の構文[エラー](/glossary/エラー/)、またはモジュールバージョンとの互換性不一致が原因です。この[エラー](/glossary/エラー/)が発生すると、該当[タスク](/glossary/タスク/)が実行されず、Playbook全体の[処理](/glossary/処理/)が中断される可能性があります。

## 実際のエラーメッセージ例

```json
{
  "msg": "failed to parse: msg: 'error' Failed validating 'type' in schema['properties']['state']: 'invalid' is not one of ['present', 'absent']",
  "failed": true,
  "_ansible_no_log": false
}
```

```bash
fatal: [target_host]: FAILED! => {
  "msg": "Unsupported parameters for module: <module_name> Unsupported parameters:\n<parameter_name>\n"
}
```

## よくある原因と解決手順

### 原因1：Playbookのパラメータ指定が誤っている

[モジュール](/glossary/モジュール/)に存在しない[パラメータ](/glossary/パラメータ/)を指定したり、[パラメータ](/glossary/パラメータ/)の値が許容範囲外だったりすると、400[エラー](/glossary/エラー/)が発生します。特に[モジュール](/glossary/モジュール/)固有の[パラメータ](/glossary/パラメータ/)名やその値の形式（文字列、リスト、辞書など）を誤るケースが多いです。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```yaml
- name: Create user
  ansible.builtin.user:
    name: testuser
    state: created
    shell: /bin/bash
```

**After（修正後）：**

```yaml
- name: Create user
  ansible.builtin.user:
    name: testuser
    state: present
    shell: /bin/bash
```

上記の例では、`state`[パラメータ](/glossary/パラメータ/)に許容されていない値`created`を指定していました。正しい値は`present`または`absent`です。

### 原因2：YAMLファイルのインデント構造が正しくない

Playbookはインデント（スペース）を厳密に要求する[YAML](/glossary/yaml/)形式です。タブ文字の混在やスペース数の誤りがあると、[パラメータ](/glossary/パラメータ/)の解析に失敗し400[エラー](/glossary/エラー/)が発生します。特にネストされた[パラメータ](/glossary/パラメータ/)で問題が起きやすいです。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```yaml
- name: Install package
  ansible.builtin.apt:
    name: nginx
     update_cache: yes
    state: present
```

**After（修正後）：**

```yaml
- name: Install package
  ansible.builtin.apt:
    name: nginx
    update_cache: yes
    state: present
```

`update_cache`のインデントが誤っており、[パラメータ](/glossary/パラメータ/)として正しく認識されていません。各[パラメータ](/glossary/パラメータ/)は同じインデントレベルで記述する必要があります。

### 原因3：モジュールのバージョンとパラメータの互換性がない

Ansibleの[バージョンアップ](/glossary/バージョンアップ/)によって[モジュール](/glossary/モジュール/)の[パラメータ](/glossary/パラメータ/)が追加・変更・[削除](/glossary/削除/)されることがあります。古いPlaybookを新しいAnsibleで実行したり、その逆をしたりすると、存在しない[パラメータ](/glossary/パラメータ/)の指定となり400[エラー](/glossary/エラー/)が発生します。

**Before（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```yaml
- name: Manage firewall rule
  ansible.builtin.firewalld:
    service: http
    permanent: true
    offline: yes
    state: enabled
```

**After（修正後）：**

```yaml
- name: Manage firewall rule
  ansible.builtin.firewalld:
    service: http
    permanent: true
    state: enabled
```

`offline`[パラメータ](/glossary/パラメータ/)が古い[バージョン](/glossary/バージョン/)の[モジュール](/glossary/モジュール/)[仕様](/glossary/仕様/)であり、新しいAnsibleでは[削除](/glossary/削除/)された可能性があります。最新の[モジュール](/glossary/モジュール/)[仕様](/glossary/仕様/)に合わせて[パラメータ](/glossary/パラメータ/)を[修正](/glossary/修正/)しました。

## ツール固有の注意点

Ansibleの400[エラー](/glossary/エラー/)は複合的な要因が絡むため、段階的な[確認](/glossary/確認/)が重要です。まず構文レベルでの[エラー](/glossary/エラー/)を検出し、次に意味レベルでの[パラメータ](/glossary/パラメータ/)[検証](/glossary/検証/)を行います。

`ansible-playbook --syntax-check`[コマンド](/glossary/コマンド/)は基本的な[YAML](/glossary/yaml/)構文[エラー](/glossary/エラー/)を検出しますが、[パラメータ](/glossary/パラメータ/)の有効性までは[検証](/glossary/検証/)しません。そのため、構文[チェック](/glossary/チェック/)を[パス](/glossary/パス/)しても400[エラー](/glossary/エラー/)が実行時に発生することがあります。

また、`ansible-doc`[コマンド](/glossary/コマンド/)で[モジュール](/glossary/モジュール/)の[ドキュメント](/glossary/ドキュメント/)を参照する際は、現在のAnsible[バージョン](/glossary/バージョン/)に[対応](/glossary/対応/)する[ドキュメント](/glossary/ドキュメント/)が表示される点に注意してください。異なる[バージョン](/glossary/バージョン/)間で[パラメータ](/glossary/パラメータ/)が変わっている場合は、対象ノードのAnsible[バージョン](/glossary/バージョン/)と合わせる必要があります。

リモートノードとコントロールノード（Playbook実行マシン）のAnsible[バージョン](/glossary/バージョン/)が異なる場合、[モジュール](/glossary/モジュール/)の互換性問題が発生しやすいです。特に`ansible.builtin`以外のコレクションモジュール（`community.*`や`ansible.windows`など）を使用する場合は、[インストール](/glossary/インストール/)済みコレクションの[バージョン](/glossary/バージョン/)もPlaybookの[パラメータ](/glossary/パラメータ/)指定に影響します。

## それでも解決しない場合

**1. 構文[チェック](/glossary/チェック/)を実行する：**

```bash
ansible-playbook site.yml --syntax-check
```

この[コマンド](/glossary/コマンド/)で[YAML](/glossary/yaml/)の基本的な構文[エラー](/glossary/エラー/)を検出できます。

**2. モジュールドキュメントを[確認](/glossary/確認/)する：**

```bash
ansible-doc ansible.builtin.user
```

[モジュール](/glossary/モジュール/)名を指定して、[対応](/glossary/対応/)する[パラメータ](/glossary/パラメータ/)一覧と説明を表示します。

**3. Ansible[バージョン](/glossary/バージョン/)を[確認](/glossary/確認/)する：**

```bash
ansible --version
pip show ansible
```

現在[インストール](/glossary/インストール/)済みのAnsible[バージョン](/glossary/バージョン/)と、[インストール](/glossary/インストール/)済みコレクションを[確認](/glossary/確認/)します。

**4. ターゲットノードで詳細な[エラー](/glossary/エラー/)情報を得る：**

```bash
ansible-playbook site.yml -vvv
```

`-vvv`オプションで最大レベルの詳細出力を表示し、[エラーメッセージ](/glossary/エラーメッセージ/)から具体的な問題箇所を特定します。

**5. 公式[リソース](/glossary/リソース/)を参照する：**

Ansibleの公式[ドキュメント](/glossary/ドキュメント/)（https://docs.ansible.com/）でモジュール仕様を確認し、お使いのAnsibleバージョンに対応したパラメータを確認してください。特にモジュールの`DEPRECATED`セクションを確認し、非推奨になったパラメータがないか確認します。

---

*免責事項：本記事の内容は、執筆時点の公開情報をもとに作成したものです。[ソフトウェア](/glossary/ソフトウェア/)の[仕様](/glossary/仕様/)は予告なく変更されることがあります。最新の情報は各[ツール](/glossary/ツール/)の公式サポートページをご[確認](/glossary/確認/)ください。本記事の情報を利用した結果生じたいかなる損害についても、著者および運営者は責任を負いかねます。*