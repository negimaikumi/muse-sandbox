# Claude 使用量データ取得の検証(クラウド実行セッション)

- 確認日時: 2026-12-31 08:36〜08:38 UTC(17:36〜17:38 JST)
- 環境: Claude Code クラウド実行セッション(スケジュール起動)、Claude Code 2.1.358

## 結論

**取得できた。** 独立した2つの方法で同じ値が得られた。

| 枠 | 使用率 | リセット時刻 | `resets_at`(Unix秒) |
|---|---|---|---|
| 5時間枠 | 5% | 2026-12-31 12:10 UTC(21:10 JST) | 1798719000 |
| 7日枠 | 1% | 2027-01-05 11:00 UTC(20:00 JST) | 1799146800 |

値は確認時点のもの。

## 取得できた方法

### 方法1: ヘッドレス実行の stream-json 出力(自動化向き)

```sh
claude -p "Reply with OK only." --model haiku --tools "" \
  --output-format stream-json --verbose </dev/null \
  | jq -c 'select(.type == "rate_limit_event") | .rate_limit_info.unifiedWindows'
```

`rate_limit_event` の `rate_limit_info.unifiedWindows` に、`five_hour` と `seven_day` の `utilization` と `resetsAt` が入っていた。

- `utilization` は 0〜1 の割合(実測値は 0.05 と 0.01)。方法2の `used_percentage`(5 と 1)と照合して確認した。

### 方法2: ステータスライン(ローカルと同じ `rate_limits`)

tmux 内で対話モードの `claude` を別に起動し、`--settings` で一時的なステータスライン用スクリプトを渡して、標準入力の JSON を記録した。

- 起動直後: `rate_limits` は `null`
- 短いプロンプトを1回送信した後:

```json
{"five_hour":{"used_percentage":5,"resets_at":1798719000},"seven_day":{"used_percentage":1,"resets_at":1799146800}}
```

最初の API 応答の後にだけ現れる点は、[公式ドキュメント](https://code.claude.com/docs/en/statusline)の記載どおり。初回起動時は、テーマ選択やフォルダ信頼の画面を進める操作が必要だった。

## 取得できなかった手段

| 手段 | 結果 |
|---|---|
| `claude -p "/usage" --output-format json` | 正常終了したが、セッションのコストとトークン数だけで、5時間枠・7日枠の情報はなし |
| 環境変数(`claude`・`rate`・`usage`・`limit` などを含む名前のみ確認) | 使用率やリセット時刻を示す名前は見当たらず |
| `~/.claude.json`、このセッションの記録ファイル(キー名を検索) | 該当するキーなし |
| `~/.claude/policy-limits.json`(最上位のキー名のみ確認) | 使用量を示すキーなし |
| 診断ログファイル(該当語を検索) | 一致なし |

## 注意点

- どちらの方法も、別の `claude` を起動してモデルを1回呼び出すため、使用枠をわずかに消費する。実行中のセッション自身の値を、呼び出しなしで直接読む手段は見つからなかった。
- 確認は1回のセッションのみ。時間をおいた再現や、他の環境・プランでの動作は未確認。
- claude.ai の使用量ページへのアクセスやスクレイピングはしていない。トークンなどの秘密の値は出力・記録していない。
