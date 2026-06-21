# HTML資料テンプレート（Step 5）

Step 3・4 の成果を1枚のHTMLに統合する。

この資料は、対象機能を知らないメンバーが既存仕様を理解できることを最優先にする。
コード構造の説明は、仕様理解を補強する根拠として後半に置く。

## 基本方針

- 最初にコード名・クラス名から説明しない。
- まず「業務上何が起きるか」を説明し、その後に「コード上どこで実現されているか」を示す。
- 正常系、例外系、状態遷移、業務ルール、落とし穴は分けて書く。
- 主要な仕様説明には `path:line` または `path:symbol` の根拠を付ける。
- コードから判断できないことは「不明」と明記する。
- 図は最低限、状態遷移図、処理フロー図、アーキテクチャ図を入れる。ただし状態遷移が「明示的な状態遷移なし」の場合は状態遷移図を省略してよい。
- SVGは `knowledge/svg-guide.md` の生成・アクセシビリティ・検証規約に従う。

## 章立て

1. この資料で分かること
2. 機能の全体像
3. 業務シナリオ
4. 用語・登場人物
5. 入口一覧
6. 主要な業務ルール
7. 状態遷移
8. 正常系の処理フロー
9. 例外系・分岐パターン
10. データの意味
11. 実装構造
12. 既存テストとテスト欠落
13. 仕様書との差分・矛盾・空白
14. 落とし穴・変更時の注意点
15. 未確認事項

## HTMLスケルトン

```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>{機能名} 現状仕様・実装解説</title>
<style>
body { font-family: system-ui, sans-serif; line-height: 1.7; max-width: 1080px; margin: 0 auto; padding: 2rem; }
h1 { border-bottom: 3px solid #2563eb; padding-bottom: .3rem; }
h2 { margin-top: 2.5rem; border-left: 5px solid #2563eb; padding-left: .6rem; }
table { border-collapse: collapse; width: 100%; margin: 1rem 0; }
th, td { border: 1px solid #ddd; padding: .5rem .7rem; text-align: left; vertical-align: top; }
th { background: #f1f5f9; }
.file { font-family: ui-monospace, monospace; background: #f1f5f9; padding: .1rem .3rem; }
.unknown { color: #b91c1c; font-style: italic; }
.danger { background: #fef2f2; }
svg { max-width: 100%; height: auto; }
</style>
</head>
<body>

<h1>{機能名} 現状仕様・実装解説</h1>

<h2>1. この資料で分かること</h2>
<p>{機能の一言説明。業務上何を実現する機能かを書く。}</p>
<ul>
  <li><strong>目的:</strong> {業務目的}</li>
  <li><strong>主な利用者:</strong> {利用者/管理者/外部システムなど}</li>
  <li><strong>主な入口:</strong> {画面/API/バッチ/イベント}</li>
  <li><strong>主な更新対象:</strong> {テーブル/外部連携/通知など}</li>
  <li><strong>修正時の最大リスク:</strong> {注意点}</li>
</ul>

<h2>2. 機能の全体像</h2>
<p>{対象機能を知らない人向けに、業務の流れとして説明する。コード名から入らない。複雑な場合は適切な粒度で章を分ける。}</p>

<h2>3. 業務シナリオ</h2>
<table>
  <tr><th>場面</th><th>契機</th><th>システムの判定</th><th>結果</th><th>根拠</th></tr>
  <tr><td>{正常/例外など}</td><td>{操作/API/バッチ}</td><td>{判定}</td><td>{結果}</td><td>{path:line}</td></tr>
</table>

<h2>4. 用語・登場人物</h2>
<table>
  <tr><th>用語/人物/システム</th><th>意味・役割</th><th>コード上の対応</th><th>根拠</th></tr>
  <tr><td>{用語}</td><td>{説明}</td><td class="file">{class/table/column}</td><td>{path:line}</td></tr>
</table>

<h2>5. 入口一覧</h2>
<table>
  <tr><th>種別</th><th>入口</th><th>業務上の意味</th><th>根拠</th><th>確信度</th></tr>
  <tr><td>{API/画面/バッチ/イベント}</td><td class="file">{URL/class/method}</td><td>{説明}</td><td>{path:line}</td><td>{高/中/低}</td></tr>
</table>

<h2>6. 主要な業務ルール</h2>
<table>
  <tr><th>分類</th><th>ルール</th><th>業務上の意味</th><th>根拠</th><th>変更時の注意</th></tr>
  <tr><td>{実行条件/禁止条件/権限/状態チェックなど}</td><td>{ルール}</td><td>{意味}</td><td>{path:line}</td><td>{注意点}</td></tr>
</table>

<h2>7. 状態遷移</h2>
<p>{状態項目と遷移の概要。状態を持たない場合は「明示的な状態遷移なし」と書く。}</p>
<figure>{状態遷移図SVG}</figure>

<h2>8. 正常系の処理フロー</h2>
<p>{業務の言葉で正常系の流れを説明する。必要に応じてコード上の処理名を併記する。}</p>
<figure>{処理フロー図SVG}</figure>

<h2>9. 例外系・分岐パターン</h2>
<table>
  <tr><th>ケース</th><th>条件</th><th>挙動</th><th>データ更新</th><th>根拠</th></tr>
  <tr><td>{例外ケース}</td><td>{条件}</td><td>{挙動}</td><td>{更新なし/一部更新/不明}</td><td>{path:line}</td></tr>
</table>

<h2>10. データの意味</h2>
<table>
  <tr><th>テーブル/構造</th><th>項目</th><th>業務上の意味</th><th>更新タイミング</th><th>制約/注意点</th><th>根拠</th></tr>
  <tr><td class="file">{table/entity}</td><td>{column/field}</td><td>{意味}</td><td>{タイミング}</td><td>{制約}</td><td>{path:line}</td></tr>
</table>

<h2>11. 実装構造</h2>
<figure>{アーキテクチャ図SVG}</figure>
<table>
  <tr><th>分類</th><th>ファイル</th><th>シンボル</th><th>役割</th><th>根拠</th><th>修正時の注意</th></tr>
  <tr><td>{主修正候補/影響確認対象/参照情報}</td><td class="file">{path}</td><td>{symbol}</td><td>{役割}</td><td>{path:line}</td><td>{注意点}</td></tr>
</table>

<h2>12. 既存テストとテスト欠落</h2>
<table>
  <tr><th>種別</th><th>テスト／対象</th><th>検証観点</th><th>リスク</th><th>根拠</th></tr>
  <tr><td>{既存テスト/欠落候補}</td><td class="file">{test path または対象シナリオ}</td><td>{正常系/境界値/権限/エラー/副作用}</td><td>{欠落時の影響。既存テストなら「—」}</td><td>{path:line}</td></tr>
</table>

<h2>13. 仕様書との差分・矛盾・空白</h2>
<table>
  <tr><th>種別</th><th>内容</th><th>コードの実態</th><th>仕様書の記述</th><th>影響度</th><th>根拠</th></tr>
  <tr><td>{差分/矛盾/空白/仕様書未提供}</td><td>{内容}</td><td>{実態}</td><td>{記述}</td><td>{高/中/低}</td><td>{根拠}</td></tr>
</table>

<h2>14. 落とし穴・変更時の注意点</h2>
<ul>
  <li class="danger">{壊しやすい箇所、なぜ危険か、何を確認すべきか。根拠: path:line}</li>
</ul>

<h2>15. 未確認事項</h2>
<ul>
  <li class="unknown">{コードから判断できなかったこと、人間に確認すべきこと}</li>
</ul>

</body>
</html>
```
