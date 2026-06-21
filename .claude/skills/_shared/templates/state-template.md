# AI-DLC Task State

このファイルは1タスク専用。保存先は `aidlc-docs/{task}/state.md` とし、別タスクの状態を混在させない。

## 現在地

| 項目 | 内容 |
|---|---|
| task | `{一意なtask slug}` |
| 対象機能 | `{機能名}` |
| モード | `{quick / standard / full}` |
| 状態 | `{active / waiting_for_answer / review_waiting / approval_waiting / completed / blocked / cancelled}` |
| 現在のPhase | `{Phase1 / Phase2 / 後続Phase}` |
| 現在の作業 | `{Step名または短い説明}` |
| 最終更新 | `{ISO timestamp}` |

## 次の作業

`{再開時に実行する作業を1〜3行で記載する。待機中なら、誰の何を待っているかを書く。}`

## 成果物

| Phase | 成果物 | パス | 状態 |
|---|---|---|---|
| Phase1 | analysis | `aidlc-docs/phase1/{機能名}-analysis.md` | `{未作成 / 作成中 / ready}` |
| Phase1 | gap | `aidlc-docs/phase1/{機能名}-gap.md` | `{未作成 / 作成中 / ready}` |
| Phase1 | HTML | `{パス / モードにより省略}` | `{未作成 / ready / 省略}` |
| Phase2 | requirements | `aidlc-docs/phase2/{機能名}-requirements.md` | `{未作成 / 作成中 / ready}` |
| 共通 | questions | `{パス / なし}` | `{未回答 / 回答済み / なし}` |

## 決定事項

| ID | 決定 | 理由・根拠 |
|---|---|---|
| DEC-001 | `{モード選択、対象範囲、重要判断など}` | `{依頼 / Q-xxx / GAP-xxx / CON-xxx / path:line}` |

モード変更、対象外、制約変更、臨時ゲートは必ずここへ記録する。

## 検証状態

| 項目 | 計画 | 状態・結果 |
|---|---|---|
| コード基準 | commit `{hash}` / 未コミット差分 `{なし / 要約}` | `{一致 / stale / 未確認}` |
| 成果物SHA-256 | `{モードと承認対象に応じた正本}` | `{hash / 未取得 / 対象外}` |
| 独立レビュー | `{0回 / 1回 / 3回}` | `{未実施 / 実施済み（結果） / 対象外}` |
| 人間承認ゲート | `{0回 / 1回 / 2回}` | `{未到達 / 承認待ち / 承認済み（承認者・日時） / 対象外}` |
| 未回答要件 | 0件 | `{件数とQ/CLAR ID}` |

承認後に対象コードまたは承認対象成果物が変わった場合は、承認を失効させて状態を `active` に戻し、次の作業へ再検証内容を書く。
