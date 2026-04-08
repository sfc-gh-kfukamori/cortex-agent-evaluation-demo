# Cortex Agent Evaluation デモ

Snowflake **Cortex Agent Evaluation** 機能を使って、AI Agent の品質を定量的に測定・改善するワークフローを体験できるデモ Notebook です。

---

## 概要

このデモでは、架空の旅行予約プラットフォーム **「TravelNavi」** のカスタマーサポート Agent を題材に、以下を実践します。

- Cortex Agent の構築（Semantic View + Cortex Search Service を組み合わせたツール活用）
- 評価データセットの設計と登録
- ビルトインメトリクス + カスタムメトリクス（LLM ジャッジ）による品質評価
- 評価結果に基づく Instructions の改善と Before/After 比較

---

## デモシナリオ

**ビジネスシナリオ: 旅行予約プラットフォーム「TravelNavi」**

Agent が処理する問い合わせ：

| 問い合わせ種別 | 使用ツール |
|--------------|-----------|
| 旅行パッケージ情報の照会 | Semantic View（`travel_query`） |
| 予約状況の確認 | Semantic View（`travel_query`） |
| FAQ 検索（キャンセル、支払い等） | Cortex Search Service（`faq_search`） |

---

## デモの流れ

| # | ステップ | 内容 |
|---|---------|------|
| 1 | 環境セットアップ | データベース、テーブル、サンプルデータの作成 |
| 2 | ツール作成 | Semantic View と Cortex Search Service の構築 |
| 3 | Agent 作成 | Cortex Agent の定義と作成 |
| 4 | 評価データセット作成 | 評価用の質問（10問）と期待回答を準備 |
| 5 | Evaluation 実行 & 結果分析 | ベースライン評価の実行とメトリクス確認 |
| 6 | 改善サイクル | Instructions を改善し、再評価で効果を検証 |
| 7 | 再改善 | 評価結果の劣化原因を分析し、さらに改善 |

---

## アーキテクチャ構成

```
┌─────────────────────────────────────────────┐
│         Cortex Agent Evaluation             │
│                                             │
│  評価データセット ──► EXECUTE_AI_EVALUATION  │
│  (質問 + 期待回答)       │                   │
│                          ▼                  │
│                   Cortex Agent              │
│                  ┌────────────┐             │
│                  │ Orchestration│            │
│                  │  (Claude)   │            │
│                  └──────┬─────┘             │
│               ┌─────────┴──────────┐        │
│               ▼                    ▼        │
│       Semantic View         Cortex Search   │
│     (旅行パッケージ・         (FAQ ドキュ    │
│       予約情報)               メント)       │
│               │                    │        │
│               ▼                    ▼        │
│          GET_AI_EVALUATION_DATA             │
│          (メトリクスごとのスコア取得)         │
└─────────────────────────────────────────────┘
```

---

## 使用するメトリクス

### ビルトインメトリクス

| メトリクス | 説明 | Ground Truth 必要？ |
|-----------|------|:------------------:|
| `answer_correctness` | 回答の正確性（期待回答との意味的一致） | Yes |
| `logical_consistency` | 命令・計画・ツール呼び出しの論理的整合性 | No |

### カスタムメトリクス（LLM ジャッジ）

| メトリクス | 評価内容 |
|-----------|---------|
| `hospitality` | 敬語の使用、配慮、おもてなしの接客品質 |
| `groundedness` | ツール出力に基づく回答か、ハルシネーションがないか |

---

## 前提条件

| 要件 | 詳細 |
|------|------|
| Snowflake アカウント | Enterprise Edition 以上推奨 |
| 権限 | `ACCOUNTADMIN` または必要な権限を持つロール |
| Cortex Agent | アカウントで有効化済みであること |
| Cortex Search Service | アカウントで有効化済みであること |
| Semantic View | アカウントで有効化済みであること |
| AI Evaluation | アカウントで有効化済みであること |
| Snowflake Notebooks | ノートブック実行環境（Snowsight または Cortex Code） |

---

## セットアップ & 実行方法

1. Snowflake Notebook として `cortex_agent_evaluation_demo.ipynb` を開く
2. 上から順にセルを実行（各セクションの冒頭にある Markdown で内容を確認）
3. **Section 5 / 6** の Evaluation 実行後は、ステータス確認セルを繰り返し実行し `COMPLETED` になるまで待機

### 作成されるオブジェクト

```
TRAVEL_AGENT_EVAL_DEMO
├── RAW_DATA
│   ├── TRAVEL_PACKAGES       (旅行パッケージ: 8件)
│   ├── BOOKINGS              (予約情報: 8件)
│   └── FAQ_DOCUMENTS         (FAQ: 5件)
├── ANALYST
│   └── TRAVEL_DATA_VIEW      (Semantic View)
├── SEARCH
│   └── TRAVEL_FAQ_SEARCH     (Cortex Search Service)
├── AGENTS
│   └── TRAVEL_SUPPORT_AGENT  (Cortex Agent)
└── EVALUATION
    ├── EVAL_DATASET          (評価データセット: 10問)
    └── EVAL_CONFIG_STAGE     (評価設定 YAML ステージ)
```

---

## 改善サイクルについて

このデモでは **3段階の改善サイクル** を体験できます。

```
ベースライン評価
    │
    ▼
改善 v1: ツール選択ガイダンス強化 + 応答フォーマット改善
    │
    ▼
改善 v2: 日本語クエリ強制 + 詳細情報出力ルール追加
    │
    ▼
Before/After 定量比較（answer_correctness, hospitality, groundedness）
```

---

## 注意事項

- 本デモは **架空のデータ** を使用しています
- Cortex Agent Evaluation は Snowflake の利用クレジットを消費します
- 評価の完了には数分〜十数分かかる場合があります

---

## 関連ドキュメント

- [Cortex Agents](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents)
- [AI Evaluation](https://docs.snowflake.com/en/user-guide/snowflake-cortex/ai-evaluation)
- [Cortex Search Service](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-search/cortex-search-overview)
- [Semantic Views](https://docs.snowflake.com/en/user-guide/views-semantic)
