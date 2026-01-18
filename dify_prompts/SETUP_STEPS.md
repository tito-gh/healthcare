# Dify ワークフロー構築 - 具体的作業手順

## 前提
- Dify稼働中: http://localhost (または https://archived-measuring-venues-isolation.trycloudflare.com)
- 10個のプロンプトファイルが `dify_prompts/` に準備済み
- **使用モデル**: OpenAI GPT-5.1

## モデル選択について

| 用途 | 使用モデル | 備考 |
|------|-----------|------|
| 全ノード共通 | **GPT-5.1** | Reasoningモデル・長コンテキスト対応 |

### GPT-5.1 パラメータについて

GPT-5.1はReasoningモデルのため、従来のサンプリングパラメータは使用不可:

| パラメータ | 状態 | 備考 |
|-----------|------|------|
| temperature | ❌ 固定（1.0） | 設定不可 |
| top_p | ❌ 固定 | 設定不可 |
| max_tokens | ❌ 使用不可 | 自動制御 |
| **reasoning_effort** | ✅ 使用可 | low / medium / high |

### 推奨 reasoning_effort 設定

| ノード種別 | reasoning_effort | 理由 |
|-----------|------------------|------|
| 構造化タスク（JSON出力等） | `medium` | 精度と速度のバランス |
| 創造的タスク（分析・評価） | `high` | 深い推論が必要 |
| 最終レポート | `high` | 統合・長文生成 |

---

## Step 1: Difyにログイン・新規ワークフロー作成

### 1.1 アクセス
```
http://localhost
```
初回はアカウント作成が必要

### 1.2 新規ワークフロー作成
1. 左メニュー「スタジオ」→「アプリを作成」
2. 「最初から作成」を選択
3. アプリタイプ: **ワークフロー**
4. 設定:
   - アプリ名: `RWD Research Planner`
   - 説明: `EHR-RWDを活用したRWD研究企画支援ワークフロー`
5. 「作成」をクリック

---

## Step 2: Startノードの入力変数設定

ワークフローエディタが開いたら、**Startノード**をクリックして以下の変数を追加:

| 変数名 | タイプ | オプション/デフォルト | 必須 |
|--------|--------|----------------------|------|
| `input_mode` | セレクト | `drug`, `pico`, `clinical_question` | ✅ |
| `drug` | 短いテキスト | - | ❌ |
| `indication` | 短いテキスト | - | ❌ |
| `country` | 短いテキスト | デフォルト: `Japan` | ✅ |
| `population` | 段落 | - | ❌ |
| `intervention` | 短いテキスト | - | ❌ |
| `comparator` | 短いテキスト | - | ❌ |
| `outcome` | 短いテキスト | - | ❌ |
| `question` | 段落 | - | ❌ |
| `context` | 段落 | - | ❌ |

---

## Step 3: LLMノード追加（10個）

### 3.1 input_normalizer
1. 右側パネル「+」→「LLM」をドラッグ
2. ノード名: `input_normalizer`
3. モデル: `GPT-5.1`
4. reasoning_effort: `medium`（構造化タスク）
5. **SYSTEM**: `01_input_normalizer.md` の「System Prompt」セクションをコピー
6. **USER**: `01_input_normalizer.md` の「User Prompt Template」セクションをコピー
7. 出力変数名: `normalized_input`
8. Startノードから接続線を引く

### 3.2 evidence_scout
1. 「LLM」ノード追加
2. ノード名: `evidence_scout`
3. モデル: `GPT-5.1`
4. reasoning_effort: `high`（創造的タスク）
5. **ツールを追加**: 右パネルの「ツールを追加」→「Web検索」を有効化
6. SYSTEM/USER: `02_evidence_scout.md` からコピー
7. 出力変数名: `evidence_report`
8. `input_normalizer` から接続

### 3.3 novelty_gap_mapper
1. 「LLM」ノード追加
2. ノード名: `novelty_gap_mapper`
3. SYSTEM/USER: `03_novelty_gap_mapper.md` からコピー
4. 入力に `{{input_normalizer.normalized_input}}` と `{{evidence_scout.evidence_report}}` を使用
5. 出力変数名: `gap_analysis`
6. `evidence_scout` から接続

### 3.4〜3.6 並列評価ノード（finer_gate, clinical_value, business_value）

`novelty_gap_mapper` の後で**3つを並列に実行**する:

#### finer_gate
- ノード名: `finer_gate`
- SYSTEM/USER: `04_finer_gate.md` からコピー
- 出力変数名: `finer_evaluation`

#### clinical_value
- ノード名: `clinical_value`
- SYSTEM/USER: `05_clinical_value.md` からコピー
- 出力変数名: `clinical_evaluation`

#### business_value
- ノード名: `business_value`
- SYSTEM/USER: `06_business_value.md` からコピー
- 出力変数名: `business_evaluation`

**接続**: `novelty_gap_mapper` → 3つすべてに接続（並列実行）

### 3.7 ehr_advantage_designer
1. 「LLM」ノード追加
2. ノード名: `ehr_advantage_designer`
3. SYSTEM/USER: `07_ehr_advantage_designer.md` からコピー
4. 出力変数名: `ehr_design`
5. 3つの評価ノード（finer_gate, clinical_value, business_value）すべてから接続

### 3.8〜3.9 並列設計ノード（phenotype_lab_spec, narrative_event_extractor）

#### phenotype_lab_spec
- ノード名: `phenotype_lab_spec`
- SYSTEM/USER: `08_phenotype_lab_spec.md` からコピー
- 出力変数名: `phenotype_spec`

#### narrative_event_extractor
- ノード名: `narrative_event_extractor`
- SYSTEM/USER: `09_narrative_event_extractor.md` からコピー
- 出力変数名: `extraction_spec`

**接続**: `ehr_advantage_designer` → 2つに並列接続

### 3.10 rwd_editor_in_chief
1. 「LLM」ノード追加
2. ノード名: `rwd_editor_in_chief`
3. モデル: `GPT-5.1`
4. reasoning_effort: `high`（最終レポート・統合タスク）
5. SYSTEM/USER: `10_rwd_editor_in_chief.md` からコピー
6. 出力変数名: `final_report`
7. `phenotype_lab_spec` と `narrative_event_extractor` 両方から接続

---

## Step 4: Endノード設定

1. Endノードをクリック
2. 出力設定:
   - 変数: `final_report`
   - ソース: `{{rwd_editor_in_chief.final_report}}`

---

## Step 5: 最終ワークフロー構成図

```
[Start]
    │
    ▼
[input_normalizer]
    │
    ▼
[evidence_scout] ← Web検索ツール
    │
    ▼
[novelty_gap_mapper]
    │
    ├──────────────────────────────┐
    ▼              ▼              ▼
[finer_gate] [clinical_value] [business_value]
    │              │              │
    └──────────────┼──────────────┘
                   ▼
        [ehr_advantage_designer]
                   │
           ┌───────┴───────┐
           ▼               ▼
  [phenotype_lab_spec] [narrative_event_extractor]
           │               │
           └───────┬───────┘
                   ▼
        [rwd_editor_in_chief]
                   │
                   ▼
                [End]
```

---

## Step 6: テスト実行

### 6.1 プレビューモード
1. 右上の「プレビュー」ボタンをクリック
2. テストデータを入力:
```
input_mode: drug
drug: daratumumab
indication: multiple myeloma
country: Japan
```
3. 「実行」をクリック
4. 各ノードの出力を確認（ノードをクリックで詳細表示）

### 6.2 確認ポイント
- [ ] input_normalizer: JSONが正しく出力されるか
- [ ] evidence_scout: Web検索が実行され、文献が取得されるか
- [ ] rwd_editor_in_chief: Markdownレポートが生成されるか

---

## Step 7: アプリとして公開

### 7.1 公開設定
1. 右上の「公開」ボタンをクリック
2. 「公開を更新」をクリック

### 7.2 公開URLの取得
1. 左上の「概要」タブ
2. 「公開URL」をコピー
3. 同僚に共有:
```
https://archived-measuring-venues-isolation.trycloudflare.com/workflow/[ワークフローID]
```

---

## トラブルシューティング

### Web検索が動かない
1. Dify管理画面 → 設定 → ツールプロバイダー
2. 「SerpAPI」または「Tavily」のAPIキーを設定
3. ワークフローに戻り、evidence_scoutノードでツールを再有効化

### 出力が途切れる
- Max Tokensを増加（rwd_editor_in_chief: 10000以上推奨）

### 変数が渡らない
- 変数名の大文字小文字を確認
- 接続線が正しく繋がっているか確認

---

## 作業チェックリスト

- [ ] Step 1: ワークフロー作成
- [ ] Step 2: Start変数設定（10個）
- [ ] Step 3.1: input_normalizer
- [ ] Step 3.2: evidence_scout（+Web検索ツール）
- [ ] Step 3.3: novelty_gap_mapper
- [ ] Step 3.4: finer_gate
- [ ] Step 3.5: clinical_value
- [ ] Step 3.6: business_value
- [ ] Step 3.7: ehr_advantage_designer
- [ ] Step 3.8: phenotype_lab_spec
- [ ] Step 3.9: narrative_event_extractor
- [ ] Step 3.10: rwd_editor_in_chief
- [ ] Step 4: Endノード設定
- [ ] Step 5: 接続確認
- [ ] Step 6: テスト実行
- [ ] Step 7: 公開

---

*作成日: 2026-01-18*
