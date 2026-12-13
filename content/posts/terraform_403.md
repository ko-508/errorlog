---
title: "Terraform の 403 エラー：原因と解決策"
date: 2026-06-09
description: "クラウドプロバイダーでリソースの作成・変更が拒否された"
tags: ["Terraform"]
errorCode: "403"
service: "Terraform"
error_type: "403"
components: ["Provider", "State"]
related_services: ["AWS", "IAM", "EC2", "SCP", "AWS Organizations"]
trend_incident: true
---
## エラーの概要

Terraform が [AWS](/glossary/aws/) などのクラウドプロバイダーに[リソース](/glossary/リソース/)の作成・[更新](/glossary/更新/)・[削除](/glossary/削除/)を要求したとき、[IAM](/glossary/iam/) [ポリシー](/glossary/ポリシー/)または SCP（Service Control Policy）により操作が拒否される状態です。この[エラー](/glossary/エラー/)は実行[ロール](/glossary/ロール/)に必要な[権限](/glossary/権限/)がないか、組織レベルの制限によって操作が許可されていないことを示しています。

## 実際のエラーメッセージ例

```json
{
  "Error": {
    "Code": "AccessDenied",
    "Message": "User: arn:aws:iam::123456789012:user/terraform-user is not authorized to perform: ec2:RunInstances on resource: arn:aws:ec2:us-east-1:123456789012:instance/* with an implicit deny in user-based policy"
  }
}
```

```
Error: error creating EC2 Instance: UnauthorizedOperation.Unavailable: You are not authorized to perform this operation.
        status code: 403, request id: <request-id>

  on main.tf line 10, in resource "aws_instance" "example":
  10: resource "aws_instance" "example" {
```

## よくある原因と解決手順

### 原因1：実行ロールに IAM ポリシーの権限が不足している

Terraform を実行する[ユーザー](/glossary/ユーザー/)または[ロール](/glossary/ロール/)に、[リソース](/glossary/リソース/)作成に必要な [IAM](/glossary/iam/) [権限](/glossary/権限/)がアタッチされていません。例えば EC2 [インスタンス](/glossary/インスタンス/)を起動する場合、`ec2:RunInstances` [アクション](/glossary/アクション/)の許可が必要です。[IAM](/glossary/iam/) ポリシーシミュレーター（[ポリシー](/glossary/ポリシー/)が実際に機能するかを事前検証する[ツール](/glossary/ツール/)）で実際に[権限](/glossary/権限/)が付与されているかを[確認](/glossary/確認/)し、不足している[権限](/glossary/権限/)を[ポリシー](/glossary/ポリシー/)に追加します。

**修正前（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    }
  ]
}
```

**修正後：**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeSecurityGroups",
        "ec2:RunInstances",
        "ec2:StopInstances",
        "ec2:TerminateInstances",
        "ec2:CreateTags"
      ],
      "Resource": "*"
    }
  ]
}
```

### 原因2：SCP（Service Control Policy）が実行を制限している

[AWS](/glossary/aws/) Organizations で[設定](/glossary/設定/)された SCP が[リソース](/glossary/リソース/)作成を明示的に拒否しているか、特定サービスの使用を制限している可能性があります。SCP は [IAM](/glossary/iam/) [ポリシー](/glossary/ポリシー/)より上位の制限であり、[IAM](/glossary/iam/) [ポリシー](/glossary/ポリシー/)で許可していても SCP で拒否されば操作は実行できません。[AWS](/glossary/aws/) Organizations の[コンソール](/glossary/コンソール/)で適用されている SCP を[確認](/glossary/確認/)し、Terraform の実行に必要な[アクション](/glossary/アクション/)を許可するように SCP を[修正](/glossary/修正/)します。

**修正前（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "ec2:RunInstances",
        "ec2:CreateVolume"
      ],
      "Resource": "*"
    }
  ]
}
```

**修正後：**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "*",
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": [
        "organizations:LeaveOrganization"
      ],
      "Resource": "*"
    }
  ]
}
```

### 原因3：別のアカウントやリージョンのリソースを変更しようとしている

Terraform の provider [設定](/glossary/設定/)で指定されている [AWS](/glossary/aws/) [アカウント](/glossary/アカウント/) [ID](/glossary/id/) やリージョンと、実際に操作しようとしている[リソース](/glossary/リソース/)が一致していないケースです。tfstate [ファイル](/glossary/ファイル/)（Terraform の状態を記録する[ファイル](/glossary/ファイル/)）に記録された[リソース](/glossary/リソース/) ARN が、現在の実行環境と異なる[アカウント](/glossary/アカウント/)・リージョンを指しているため、操作権限がない[リソース](/glossary/リソース/)へのアクセスが試みられます。provider ブロックの account_id・region と、[リソース](/glossary/リソース/)定義を[確認](/glossary/確認/)して一致させます。

**修正前（[エラー](/glossary/エラー/)が起きる[コード](/glossary/コード/)）：**

```hcl
provider "aws" {
  region = "us-east-1"
  # account_idを明示していない、または別のアカウントを指している
}

resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
  # tfstateには別アカウントのリソースが記録されている場合がある
}
```

**修正後：**

```hcl
provider "aws" {
  region = "us-east-1"
  assume_role {
    role_arn = "arn:aws:iam::123456789012:role/terraform-role"
  }
}

resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
  # 同じアカウント・リージョンのリソースが対象
}
```

## ツール固有の注意点

Terraform で 403 [エラー](/glossary/エラー/)が発生した場合、まず `terraform plan` を実行して、どの[リソース](/glossary/リソース/)のどの[アクション](/glossary/アクション/)（RunInstances、PutBucketPolicy など）が拒否されるかを特定することが重要です。[AWS](/glossary/aws/) [IAM](/glossary/iam/) ポリシーシミュレーターを使用して、対象の[ロール](/glossary/ロール/)・[ユーザー](/glossary/ユーザー/)に対して特定の[アクション](/glossary/アクション/)が許可されているかどうかを事前に[検証](/glossary/検証/)できます。

また、Terraform State [ファイル](/glossary/ファイル/)（tfstate）に記録された[リソース](/glossary/リソース/)情報が実際の[クラウド](/glossary/クラウド/)[環境](/glossary/環境/)と不一致している場合、`terraform refresh` で状態を再同期したり、必要に応じて `terraform import` で[リソース](/glossary/リソース/)を再度管理下に置くことで問題が解決するケースもあります。特にマルチアカウント[環境](/glossary/環境/)や複数リージョンを管理している場合は、AssumeRole を使用して適切なクロスアカウントアクセスを[設定](/glossary/設定/)することをお勧めします。

## それでも解決しない場合

[AWS](/glossary/aws/) CloudTrail（[AWS](/glossary/aws/) [API](/glossary/api/) の呼び出しを記録するサービス）の[イベント](/glossary/イベント/)履歴を[確認](/glossary/確認/)して、Terraform が[送信](/glossary/送信/)した[リクエスト](/glossary/リクエスト/)がどの[アクション](/glossary/アクション/)で拒否されたかの詳細を[確認](/glossary/確認/)します。CloudTrail [ダッシュボード](/glossary/ダッシュボード/)で該当する [API](/glossary/api/) コールを探し、`errorCode` および `errorMessage` [フィールド](/glossary/フィールド/)を[確認](/glossary/確認/)することで、[IAM](/glossary/iam/) ポリシーシミュレーターでは検出できない組織レベルの制限や、リソースベースの[ポリシー](/glossary/ポリシー/)による拒否を発見できます。

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/terraform-role \
  --action-names ec2:RunInstances \
  --resource-arns arn:aws:ec2:us-east-1:123456789012:instance/*
```

上記[コマンド](/glossary/コマンド/)で各[アクション](/glossary/アクション/)の評価結果（`EvaluationResult`）を[確認](/glossary/確認/)し、`allowed` が false の場合はどの[ポリシー](/glossary/ポリシー/)により拒否されているかを特定できます。公式の Terraform [AWS](/glossary/aws/) Provider [ドキュメント](/glossary/ドキュメント/)で、対象[リソース](/glossary/リソース/)に必要な [IAM](/glossary/iam/) [アクション](/glossary/アクション/)の一覧を[確認](/glossary/確認/)し、実行[ロール](/glossary/ロール/)の[ポリシー](/glossary/ポリシー/)と照らし合わせることも有効です。

---

*免責事項：本記事の内容は、執筆時点の公開情報をもとに作成したものです。[ソフトウェア](/glossary/ソフトウェア/)の[仕様](/glossary/仕様/)は予告なく変更されることがあります。最新の情報は各[ツール](/glossary/ツール/)の公式サポートページをご[確認](/glossary/確認/)ください。本記事の情報を利用した結果生じたいかなる損害についても、著者および運営者は責任を負いかねます。*