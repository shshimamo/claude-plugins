# shshimamo-plugins

Claude Code plugins by shshimamo

## インストール

### マーケットプレイス登録（初回のみ）

```
/plugin marketplace add shshimamo/claude-plugins
```

### プラグインインストール

```
/plugin install <plugin-name>@shshimamo-plugins
```

---

## プラグイン一覧

### todo

日々のTodo管理スキル。登録・完了・現状確認ができる。

```
/plugin install todo@shshimamo-plugins
```

| コマンド | 説明 |
|---------|------|
| `/todo` | 一覧表示・提案 |
| `/todo add タスク名` | タスク追加 |
| `/todo done: 1` | タスク完了 |
| `/todo rm: 1` | タスクをゴミ箱へ |
| `/todo memo add: 1 内容` | メモ追加 |

---

### review

カスタムルールを加えたコードレビュースキル。プロジェクト固有・共通のレビュー観点をmdで管理し育てていける。

```
/plugin install review@shshimamo-plugins
```

| コマンド | 説明 |
|---------|------|
| `/review-custom` | カスタムルールでコードレビュー |
| `/review-update` | レビュールールを更新 |

---

### checkpoint

セッションの作業状況をタスクごとにファイル保存し、次のセッションで再開できる。セッションが途切れやすい環境で有効。

```
/plugin install checkpoint@shshimamo-plugins
```

| コマンド | 説明 |
|---------|------|
| `/checkpoint` | 現在の作業状況を保存 |
| `/checkpoint resume` | 過去のチェックポイントから再開 |

保存先: `~/.checkpoint/<task-name>/yyyymmddhhmm.md`

---

### dev

仕様をもとにコードを調査・計画・実行する開発スキル。計画と実行の2コマンド構成。

```
/plugin install dev@shshimamo-plugins
```

| コマンド | 説明 |
|---------|------|
| `/dev plan <仕様>` | コード調査・計画立案・アウトプット生成 |
| `/dev exec` | 計画に従って実装を実行 |

**`/dev plan` の流れ:**
1. 仕様をヒアリングし、プロジェクト名・フィーチャー名を決める
2. `decisions.md`（決定）と `questions.md`（問い）を作る。以降は、合意するたびに次へ進む前に書く
3. タスク種別を判断（new / feature / bugfix / refactor）
4. 既存コードを調査し、`investigation/` に記録して用語をそろえる
5. 大事な問いを 1 つずつ決める（試さないと決められないことは、先に小さく試す）
6. `plan.md`、種別に応じたシーケンス図・DB設計など、`tasks.md` を作る

決定の内容は `decisions.md` だけに書き、ほかのファイルからは `D12` のような番号で参照する。

保存先: `~/.claude-plugins/dev/<project-name>/<feature-name>/`

---

### repo-know

会話からプロジェクトの技術・ドメイン知識を抽出して蓄積する。セッションをまたいで知識を育てていける。

```
/plugin install repo-know@shshimamo-plugins
```

| コマンド | 説明 |
|---------|------|
| `/repo-know` | 会話から知識を抽出・保存 |
| `/repo-know show` | 蓄積された知識を表示 |

保存先: `~/.repo-know/<project-name>/`（tech.md / domain.md / decisions.md）

---

### figure

会話の説明やPRの概要を開発の図にする。標準は HTML を保存し、Artifact として公開したり、Slack の自分宛て DM に送ったり、Mermaid入りのmdを [mo](https://github.com/k1LoW/mo) で開いたりもできる。

```
/plugin install figure@shshimamo-plugins
```

| コマンド | 説明 |
|---------|------|
| `/figure [対象]` | 直前の説明を図にした HTML（SVG）を保存する |
| `/figure publish [対象]` | 図の HTML を Artifact として公開する（共有用） |
| `/figure slack [対象]` | 図の HTML を自分宛ての Slack DM に送る（Slack MCP が必要） |
| `/figure md [対象]` | Mermaid入りのmdにして mo で開く |
| `/figure pr` | ブランチの差分から図付きのPR概要を作る（md） |

保存先: `~/.claude-plugins/figure/<project-name>/`

図の作法は [figure-docs](https://github.com/u-ichi/agent-plugins/tree/main/plugins/figure-docs)（MIT License）を元にしている。

---

### prompt-insight

プロンプトログを自動収集・分析し、繰り返しパターンをスキル化・CLAUDE.md化する提案を行う。

```
/plugin install prompt-insight@shshimamo-plugins
```

**セットアップ（初回のみ）**

```
/prompt-insight setup
```

`UserPromptSubmit` フックを自動設定し、以降のプロンプトを `~/.prompt-insight/logs/` に記録する。

手動でセットアップする場合:

```bash
# ログディレクトリ作成
mkdir -p ~/.prompt-insight/logs

# hook.sh をコピー（プラグインキャッシュのパスは適宜調整）
cp ~/.claude/plugins/cache/shshimamo-plugins/prompt-insight/<hash>/hooks/prompt-logger.sh ~/.prompt-insight/hook.sh
chmod +x ~/.prompt-insight/hook.sh
```

`~/.claude/settings.json`（または `settings.local.json`）に以下を追加:

```json
"hooks": {
  "UserPromptSubmit": [
    {
      "matcher": "",
      "hooks": [
        {
          "type": "command",
          "command": "bash ~/.prompt-insight/hook.sh"
        }
      ]
    }
  ]
}
```

| コマンド | 説明 |
|---------|------|
| `/prompt-insight setup` | フック設定・初期化 |
| `/prompt-insight` | パターン分析・改善提案 |

分析結果例:
```
1. 「commit + PR作成」(23回) → /ship スキル化を提案
2. 「テストも書いて」(12回)  → CLAUDE.md 追記を提案
```
