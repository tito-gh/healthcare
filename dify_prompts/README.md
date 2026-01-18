# RWD Research Planner - Dify ワークフロー構築ガイド

## 概要

このディレクトリには、RWD研究企画ワークフローをDifyで構築するためのプロンプトテンプレートが含まれています。

## ファイル一覧

| ファイル | ノード名 | 役割 |
|---------|---------|------|
| 01_input_normalizer.md | input_normalizer | 入力の正規化（薬剤/PICO/CQ） |
| 02_evidence_scout.md | evidence_scout | 先行研究調査 |
| 03_novelty_gap_mapper.md | novelty_gap_mapper | ギャップ分析・新規性評価 |
| 04_finer_gate.md | finer_gate | FINER基準評価 |
| 05_clinical_value.md | clinical_value | 臨床価値評価 |
| 06_business_value.md | business_value | ビジネス価値評価 |
| 07_ehr_advantage_designer.md | ehr_advantage_designer | EHR活用設計 |
| 08_phenotype_lab_spec.md | phenotype_lab_spec | フェノタイプ定義 |
| 09_narrative_event_extractor.md | narrative_event_extractor | テキスト抽出仕様 |
| 10_rwd_editor_in_chief.md | rwd_editor_in_chief | 統合レポート作成 |

---

## ワークフロー構築手順

### Step 1: Difyで新規ワークフロー作成

1. http://localhost/apps にアクセス
2. 「アプリを作成」→「ワークフロー」を選択
3. アプリ名: `RWD Research Planner`
4. 説明: `EHR-RWDを活用したRWD研究企画支援ワークフロー`

### Step 2: 入力変数の設定（Startノード）

Startノードをクリックし、以下の変数を追加:

```yaml
変数一覧:
  - 変数名: input_mode
    タイプ: セレクト
    オプション:
      - drug（薬剤起点）
      - pico（PICO起点）
      - clinical_question（CQ起点）
    必須: はい

  - 変数名: drug
    タイプ: テキスト
    説明: 対象薬剤（一般名）
    必須: いいえ（drugモード時は必須）

  - 変数名: indication
    タイプ: テキスト
    説明: 対象疾患/適応
    必須: いいえ（drugモード時は必須）

  - 変数名: country
    タイプ: テキスト
    デフォルト: Japan
    必須: はい

  - 変数名: population
    タイプ: 段落
    説明: 対象集団（PICOモード）
    必須: いいえ

  - 変数名: intervention
    タイプ: テキスト
    説明: 介入（PICOモード）
    必須: いいえ

  - 変数名: comparator
    タイプ: テキスト
    説明: 比較対照（PICOモード）
    必須: いいえ

  - 変数名: outcome
    タイプ: テキスト
    説明: 評価項目（PICOモード）
    必須: いいえ

  - 変数名: question
    タイプ: 段落
    説明: 臨床的疑問（CQモード）
    必須: いいえ

  - 変数名: context
    タイプ: 段落
    説明: 追加コンテキスト
    必須: いいえ
```

### Step 3: LLMノードの追加

#### 3.1 input_normalizer ノード

1. ツールボックスから「LLM」をドラッグ
2. ノード名: `input_normalizer`
3. モデル: Claude 3.5 Sonnet
4. `01_input_normalizer.md` の System Prompt と User Prompt をコピー
5. 出力変数: `normalized_input`

#### 3.2 evidence_scout ノード

1. 「LLM」ノードを追加
2. ノード名: `evidence_scout`
3. **ツールを有効化**: Web検索
4. `02_evidence_scout.md` のプロンプトをコピー
5. 入力: `{{input_normalizer.normalized_input}}`

#### 3.3 novelty_gap_mapper ノード

1. 「LLM」ノードを追加
2. ノード名: `novelty_gap_mapper`
3. 入力:
   - `{{input_normalizer.normalized_input}}`
   - `{{evidence_scout.evidence_report}}`

#### 3.4 評価ノード（並列実行）

**Difyの並列分岐を使用:**

1. `novelty_gap_mapper` の後に「並列分岐」ノードを追加
2. 3つの分岐を作成:
   - 分岐1: `finer_gate`
   - 分岐2: `clinical_value`
   - 分岐3: `business_value`

各分岐にLLMノードを配置し、対応するプロンプトを設定。

#### 3.5 設計ノード

評価ノードの後に:

1. `ehr_advantage_designer` ノードを追加
2. その後に並列分岐:
   - 分岐1: `phenotype_lab_spec`
   - 分岐2: `narrative_event_extractor`

#### 3.6 rwd_editor_in_chief ノード

1. 全ノードの出力を入力として受け取る
2. `10_rwd_editor_in_chief.md` のプロンプトを設定
3. 出力: `final_report`

### Step 4: ノード接続

```
[Start]
    ↓
[input_normalizer]
    ↓
[evidence_scout] ← Web検索ツール
    ↓
[novelty_gap_mapper]
    ↓
[並列分岐] ─────────────────────────────────
    ├─ [finer_gate]
    ├─ [clinical_value]
    └─ [business_value]
─────────────────────────────────────────────
    ↓
[ehr_advantage_designer]
    ↓
[並列分岐] ─────────────────────────────────
    ├─ [phenotype_lab_spec]
    └─ [narrative_event_extractor]
─────────────────────────────────────────────
    ↓
[rwd_editor_in_chief]
    ↓
[End] → final_report (Markdown)
```

### Step 5: テスト実行

1. 右上の「プレビュー」ボタンをクリック
2. テストデータを入力:
   ```
   input_mode: drug
   drug: daratumumab
   indication: multiple myeloma
   country: Japan
   ```
3. 各ノードの出力を確認

### Step 6: アプリとして公開

1. 「公開」ボタンをクリック
2. アプリタイプ: ワークフロー
3. 公開設定を確認して公開

---

## 簡易版ワークフロー（最小構成）

フル構成が複雑な場合、まず以下の最小構成で動作確認:

```
[Start] → [input_normalizer] → [evidence_scout] → [rwd_editor_in_chief_simple] → [End]
```

この構成で動作確認後、段階的にノードを追加。

---

## トラブルシューティング

### Web検索が動作しない
- Dify設定 → ツール → 組み込みツール → Web検索を有効化
- API キーが設定されているか確認

### ノード間の変数が渡らない
- 変数名の確認（大文字小文字を区別）
- 接続線が正しく繋がっているか確認

### 出力が途切れる
- Max Tokensを増加（推奨: 8000以上）
- 長い出力は分割を検討

---

## 次のステップ

1. ワークフローが動作確認できたら、サーバーデプロイへ
2. `DEPLOY.md` を参照
