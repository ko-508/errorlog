---
title: "PostgreSQLデッドロックの原因と対処法"
date: 2026-09-18
draft: false
description: "PostgreSQLのERROR: deadlock detectedは、複数のトランザクションが互いのロック解放を待つと発生します。サーバーログの確認方法、更新順序の統一、40P01を使った再試行、deadlock_timeoutとの違いを説明します。"
tags: ["PostgreSQL"]
images: ["og/posts/postgresql_deadlock_detected.png"]
errorCode: "ERROR: deadlock detected"
urgency: "high"
service: "PostgreSQL"
error_type: "deadlock_detected"
components: ["transaction", "row lock", "deadlock"]
related_services: []
trend_incident: false
---

## 冒頭まとめ

PostgreSQLで次の[エラー](/glossary/エラー/)が出た場合、複数の[トランザクション](/glossary/トランザクション/)が互いのロック解放を待っています。

```text
ERROR:  deadlock detected
DETAIL:  Process 1234 waits for ShareLock on transaction 5678; blocked by process 4321.
Process 4321 waits for ShareLock on transaction 5679; blocked by process 1234.
HINT:  See server log for query details.
```

最も重要な対策は、複数の行や表を[更新](/glossary/更新/)する順序をすべての[処理](/glossary/処理/)で統一することです。そのうえで、SQLSTATE `40P01`を検出したら[トランザクション](/glossary/トランザクション/)全体を再試行します。

`deadlock_timeout`を長くしたり短くしたりしても、デッドロックの原因そのものはなくなりません。まずサーバーログで衝突した問い合わせを特定し、ロックを取る順序を直してください。

## deadlock detectedとは

デッドロックは、2つ以上の[トランザクション](/glossary/トランザクション/)が互いに必要なロックを持ち、どちらも先へ進めなくなった状態です。

たとえば、[トランザクション](/glossary/トランザクション/)Aが行1を[更新](/glossary/更新/)してから行2を待ち、[トランザクション](/glossary/トランザクション/)Bが行2を[更新](/glossary/更新/)してから行1を待つと、待ち合わせの輪ができます。PostgreSQLはこの状態を自動で検出し、関係する[トランザクション](/glossary/トランザクション/)の1つを中断して[処理](/glossary/処理/)を進めます。

どの[トランザクション](/glossary/トランザクション/)が中断されるかは予測しにくく、[アプリケーション](/glossary/アプリケーション/)側で決めつけてはいけません。明示的に`LOCK TABLE`を使っていなくても、通常の`UPDATE`が取得する行ロックだけで発生します。これらの動作は[PostgreSQL公式文書のDeadlocks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS)で説明されています。

この[エラー](/glossary/エラー/)のSQLSTATEは`40P01`、条件名は`deadlock_detected`です。[アプリケーション](/glossary/アプリケーション/)では文章ではなくSQLSTATEで判定すると、表示言語や文言の[変化](/glossary/変化/)に影響されにくくなります。[PostgreSQLのエラーコード一覧](https://www.postgresql.org/docs/current/errcodes-appendix.html)でも`40P01`を[確認](/glossary/確認/)できます。

## 最初にサーバーログを確認する

手元の[エラー](/glossary/エラー/)に表示される`DETAIL`には、待っている[プロセス](/glossary/プロセス/)番号、ロックの種類、[トランザクション](/glossary/トランザクション/)番号などが並びます。ただし、衝突した問い合わせ文が[クライアント](/glossary/クライアント/)側の出力に含まれない場合があります。

`HINT: See server log for query details.`と表示されたら、PostgreSQLのサーバーログを[確認](/glossary/確認/)してください。PostgreSQL本体は、[クライアント](/glossary/クライアント/)向けの詳細と[ログ](/glossary/ログ/)向けの詳細を分けて組み立て、[ログ](/glossary/ログ/)側には各[プロセス](/glossary/プロセス/)の問い合わせ文を追加します。この[処理](/glossary/処理/)は[PostgreSQL本体のdeadlock.c](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/lmgr/deadlock.c#L1075-L1140)で[確認](/glossary/確認/)できます。

[ログ](/glossary/ログ/)には次のような情報が記録されます。

```text
Process 1234: UPDATE accounts SET balance = balance - 100 WHERE acctnum = 22222;
Process 4321: UPDATE accounts SET balance = balance + 100 WHERE acctnum = 11111;
```

[プロセス](/glossary/プロセス/)番号だけを見て原因を決めず、各問い合わせがどの順序で行や表を操作しているかを比べます。

## 実行中のロック待ちを確認する

問題が発生している最中なら、`pg_stat_activity`でロック待ちの[処理](/glossary/処理/)を[確認](/glossary/確認/)できます。

```sql
SELECT
  pid,
  xact_start,
  wait_event_type,
  wait_event,
  state,
  query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock'
ORDER BY xact_start;
```

`pid`は[プロセス](/glossary/プロセス/)番号、`xact_start`は[トランザクション](/glossary/トランザクション/)の開始時刻、`query`は実行中または直前の問い合わせです。長時間開いている[トランザクション](/glossary/トランザクション/)や、同じ対象を異なる順序で[更新](/glossary/更新/)する[処理](/glossary/処理/)を探します。

`pg_stat_activity`の列とロック待ちの確認例は[PostgreSQL公式の監視統計](https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)に記載されています。閲覧権限によっては、他の利用者が実行した問い合わせ文をすべて[確認](/glossary/確認/)できません。

`DETAIL`に`relation 16384 of database ...`のような番号が表示された場合は、対象の[データベース](/glossary/データベース/)へ[接続](/glossary/接続/)して次の[SQL](/glossary/sql/)を実行すると、リレーション名へ変換できます。

```sql
SELECT 16384::regclass;
```

番号は[環境](/glossary/環境/)ごとに異なるため、[エラー](/glossary/エラー/)に表示された値へ置き換えてください。

## 原因1：更新する順序が処理ごとに違う

よくある原因は、同じ複数行を異なる順序で[更新](/glossary/更新/)していることです。次の2つの[処理](/glossary/処理/)が同時に走ると、互いに相手のロック解放を待つ可能性があります。

```sql
-- トランザクションA
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE acctnum = 11111;
UPDATE accounts SET balance = balance + 100 WHERE acctnum = 22222;
COMMIT;
```

```sql
-- トランザクションB：Aとは逆順
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE acctnum = 22222;
UPDATE accounts SET balance = balance + 100 WHERE acctnum = 11111;
COMMIT;
```

両方の[処理](/glossary/処理/)で口座番号の小さい行から[更新](/glossary/更新/)するなど、順序を統一します。

```sql
-- どの処理でも11111、22222の順に更新する
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE acctnum = 11111;
UPDATE accounts SET balance = balance + 100 WHERE acctnum = 22222;
COMMIT;
```

対象が動的に決まる場合も、主[キー](/glossary/キー/)などで並べてから同じ順序で[更新](/glossary/更新/)します。PostgreSQL公式文書も、複数の対象に対して一貫した順序でロックを取得することを基本的な防止策としています。

## 原因2：明示的なロックの順序が違う

`SELECT ... FOR UPDATE`や`LOCK TABLE`を使う[処理](/glossary/処理/)でも、取得順序が異なれば同じ問題が起こります。

たとえば、一方が`orders`をロックしてから`payments`をロックし、もう一方が逆の順番でロックすると、表同士の待ち合わせが発生します。すべての[処理](/glossary/処理/)で`orders`、`payments`の順にするなど、規則を1つに揃えてください。

同じ対象に複数のロック方式が必要な場合は、その[トランザクション](/glossary/トランザクション/)で最終的に必要となる最も強い方式を最初に取得することも公式文書で勧められています。

## 原因3：トランザクションを長時間開いている

[トランザクション](/glossary/トランザクション/)中に利用者の入力や外部[API](/glossary/api/)の応答を待つと、取得済みのロックも長く保持されます。待ち時間が長いだけの状態はデッドロックとは限りませんが、[処理](/glossary/処理/)が重なる時間が増えるため問題を起こしやすくなります。

[トランザクション](/glossary/トランザクション/)内では[データベース](/glossary/データベース/)[処理](/glossary/処理/)だけを行い、利用者入力や外部通信は可能な範囲で[トランザクション](/glossary/トランザクション/)の外へ移してください。公式文書も、利用者入力を待ちながら[トランザクション](/glossary/トランザクション/)を長時間開く設計を避けるよう説明しています。

## 40P01を検出してトランザクションを再試行する

順序を揃えても、すべての組み合わせを事前に防げない場合があります。その場合はSQLSTATE `40P01`を検出し、中断された[トランザクション](/glossary/トランザクション/)全体を最初から実行し直します。

再試行は無制限に行わず、回数の上限を設けて待ち時間を少しずつ延ばしてください。[エラー](/glossary/エラー/)になった[SQL](/glossary/sql/)だけを単独で再実行すると、[トランザクション](/glossary/トランザクション/)の前半で行った[処理](/glossary/処理/)との整合が崩れるおそれがあります。

PostgreSQL公式文書も、事前に防ぐことが難しい場合は、デッドロックで中断された[トランザクション](/glossary/トランザクション/)を再試行する方法を示しています。ただし、再試行は原因調査の代わりではありません。同じ[処理](/glossary/処理/)で繰り返し発生するなら、ロック順序と[トランザクション](/glossary/トランザクション/)範囲を直す必要があります。

## log_lock_waitsで長いロック待ちを記録する

デッドロックになる前の長いロック待ちも調べたい場合は、`log_lock_waits`を有効にします。

```sql
ALTER SYSTEM SET log_lock_waits = on;
SELECT pg_reload_conf();
```

`log_lock_waits`は、[セッション](/glossary/セッション/)が`deadlock_timeout`を超えてロックを待ったときに記録を残す[設定](/glossary/設定/)です。既定値は`off`で、変更にはスーパーユーザーまたは適切な`SET`[権限](/glossary/権限/)が必要です。[仕様](/glossary/仕様/)は[PostgreSQL公式のログ設定](https://www.postgresql.org/docs/current/runtime-config-logging.html#GUC-LOG-LOCK-WAITS)で[確認](/glossary/確認/)できます。

調査後にシステム全体の[設定](/glossary/設定/)を元へ戻す場合は、次を実行します。

```sql
ALTER SYSTEM RESET log_lock_waits;
SELECT pg_reload_conf();
```

運用環境では、既存の設定管理方法と[ログ](/glossary/ログ/)量への影響を[確認](/glossary/確認/)してから変更してください。

## deadlock_timeoutを変えれば直るのか

`deadlock_timeout`は、ロック待ちが始まってからデッドロックの検査を行うまでの時間です。既定値は1秒です。値を上げると不要な検査は減りますが、実際のデッドロックを報告するまでの時間も長くなります。

```sql
SHOW deadlock_timeout;
```

この値はデッドロックを解消する制限時間ではありません。更新順序が逆のままなら、値を変えても待ち合わせの輪は残ります。調査目的で変更する場合も、まず現在値を[確認](/glossary/確認/)し、恒久的な解決は[SQL](/glossary/sql/)や処理設計の[修正](/glossary/修正/)で行ってください。詳しい[仕様](/glossary/仕様/)は[PostgreSQL公式のロック管理設定](https://www.postgresql.org/docs/current/runtime-config-locks.html#GUC-DEADLOCK-TIMEOUT)にあります。

## 似たエラーとの違い

`could not serialize access due to concurrent update`のSQLSTATEは`40001`です。再試行が必要になる点は似ていますが、直列化できないと判断された[エラー](/glossary/エラー/)であり、互いにロックを待つ輪を検出した`40P01`とは異なります。

`canceling statement due to lock timeout`は、[設定](/glossary/設定/)した`lock_timeout`を超えてロックを取得できなかった場合の中断です。デッドロックが成立していなくても発生します。

`duplicate key value violates unique constraint`はSQLSTATE `23505`で、一意でなければならない値が重複した[エラー](/glossary/エラー/)です。同時実行中に起きることはありますが、ロックの待ち合わせを示すものではありません。

## 解決手順のまとめ

最初にサーバーログを開き、[エラー](/glossary/エラー/)に関係した[プロセス](/glossary/プロセス/)の問い合わせ文を[確認](/glossary/確認/)します。次に、同じ行や表を異なる順序で操作していないかを調べ、すべての[処理](/glossary/処理/)で順序を統一してください。

[トランザクション](/glossary/トランザクション/)内の利用者入力や外部通信を減らし、保持時間も短くします。それでも避けられない`40P01`には、回数制限付きで[トランザクション](/glossary/トランザクション/)全体を再試行します。

`deadlock_timeout`の変更は原因の[修正](/glossary/修正/)ではありません。[設定値](/glossary/設定値/)を調整する前に、問い合わせとロック取得順序を直すことが基本です。

免責事項：本記事の内容は一般的なPostgreSQL[環境](/glossary/環境/)を前提としています。[本番環境](/glossary/本番環境/)で[SQL](/glossary/sql/)や[サーバー](/glossary/サーバー/)[設定](/glossary/設定/)を変更する前に、[バックアップ](/glossary/バックアップ/)、[権限](/glossary/権限/)、監視方法、利用中のPostgreSQL版を[確認](/glossary/確認/)してください。
