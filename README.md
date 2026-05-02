# vtuber-analytics

> [metamesh](https://github.com/Islanders-Treasure0969/metamesh) フレームワーク
> を使って **VTuber 配信メタデータを構造化する** リポジトリ。
> オントロジー定義・dbt/MetricFlow スキャフォールド・Holodex API 検証
> スクリプトを保持する。**生データ (Holodex API レスポンス本体) はローカル
> 限定で、本リポジトリには含めない**。

> **データソース**: [Holodex](https://holodex.net) ([API ドキュメント](https://docs.holodex.net/))。Holodex の運営とコミュニティに感謝。本リポジトリは
> Holodex のデータを再配布せず、スキーマ参照 (`channel.id`, `video.id` 等の
> 識別子定義) と派生メタデータのみを保持している。

## このリポジトリの位置づけ

```
┌─────────────────────────────────────────────────────────┐
│  metamesh OSS (フレームワーク)                            │
│  https://github.com/Islanders-Treasure0969/metamesh    │
│  ├─ MCP server (add_concept / query_concept / ...)     │
│  └─ Skills (CBC / NBR / 可視化 / レビュー / DV 設計)     │
└─────────────────────────────────────────────────────────┘
                           ↓ 参照
┌─────────────────────────────────────────────────────────┐
│  vtuber-analytics (このリポジトリ = ドメイン実装)         │
│  ├─ ontology/         metamesh が読む SSoT             │
│  ├─ output/           metamesh が生成する派生成果物       │
│  └─ scripts/          Holodex API 検証 / 取得          │
└─────────────────────────────────────────────────────────┘
                           ↓ ローカルだけ
┌─────────────────────────────────────────────────────────┐
│  raw data (gitignore 必須、リポジトリに含めない)          │
│  ├─ data/                                              │
│  ├─ output/validation/                                 │
│  └─ *.parquet / *.csv / *.duckdb                       │
└─────────────────────────────────────────────────────────┘
```

## 何が入っているか

| パス | 内容 | 性質 |
|---|---|---|
| `ontology/concepts/*.jsonld` | 7 概念 (Streamer / Channel / Stream / Organization / Collaboration / Clip / Topic) の SKOS JSON-LD 定義 | スキーマ定義、生データなし |
| `ontology/relationships/*.jsonld` | 6 関係性の OWL ObjectProperty 定義 | 同上 |
| `output/dbt/schema.yml` | metamesh が生成した dbt model スキーマ (description + meta) | 派生スキーマ、生データなし |
| `output/semantic_layer/metricflow.yml` | metamesh が生成した MetricFlow semantic_models | 同上 |
| `output/llm_context/context.md` | metamesh が生成した LLM プロンプト用 Markdown digest | 同上 |
| `scripts/validate_holodex.py` | オントロジーの `dv:business_key` が実 Holodex API レスポンスに存在するか検証するスクリプト | コード |

## 何が入っていないか (意図的に gitignore)

- **Holodex API の生レスポンス**: API key で取った実データ、JSON dump、parquet 等
- **`output/validation/`**: 検証スクリプトの実行結果 (チャンネル ID・動画 ID のサンプルが含まれるため)
- **`data/`** や **`*.parquet` / `*.csv` / `*.duckdb`**: 取り込んだデータセット全般
- **`.env`**: API key 等の機密

`.gitignore` で全て除外済み。raw データを扱うパイプラインや分析を追加する
場合も、データ本体は git 管轄外に置くこと。

## クイックスタート

### 前提

- Python 3.11+
- [`uv`](https://github.com/astral-sh/uv) (依存管理)
- [metamesh](https://github.com/Islanders-Treasure0969/metamesh) を別途 clone
- Holodex API key (https://holodex.net で無料取得)

### metamesh を本リポジトリのオントロジーに向ける

Claude Desktop の `~/Library/Application Support/Claude/claude_desktop_config.json`
で metamesh を登録するときに、`METAMESH_ONTOLOGY_ROOT` をこのリポジトリの
`ontology/` 絶対パスに設定する:

```json
{
  "mcpServers": {
    "metamesh": {
      "command": "/path/to/uv",
      "args": [
        "--directory", "/path/to/metamesh",
        "run", "python", "-m", "metamesh.server"
      ],
      "env": {
        "METAMESH_ONTOLOGY_ROOT": "/path/to/vtuber-analytics/ontology"
      }
    }
  }
}
```

これで Claude Desktop から VTuber オントロジーに対して `add_concept` /
`query_concept` 等が叩けるようになる。

### Holodex API 検証

```bash
cd vtuber-analytics

# (1) 環境変数で:
export HOLODEX_API_KEY=<your-key>
uv run python scripts/validate_holodex.py

# (2) .env ファイル:
cp .env.example .env
# .env に key を書く
uv run python scripts/validate_holodex.py

# (3) 1Password CLI 参照 (推奨):
echo 'HOLODEX_API_KEY=op://Personal/Holodex/credential' > .env
uv run python scripts/validate_holodex.py
```

レポートは `output/validation/holodex_coverage.md` に書き出される
(gitignore 済み、ローカル限定)。

## 今後追加する予定 (ロードマップ)

| 項目 | 状態 |
|---|---|
| 7 概念 + 6 関係性のオントロジー | ✅ |
| dbt schema / MetricFlow / LLM context のサンプル成果物 | ✅ |
| Holodex API 検証スクリプト | ✅ |
| Holodex API 実取り込みパイプライン (Airflow / dbt) | 未着手 |
| dbt project 雛形 (Hub/Link/Sat 物理層) | 未着手 |
| 分析 notebook / dashboard 例 | 未着手 |
| 別データソース (YouTube Data API v3) との統合 | 未着手 |

## License

Apache-2.0 (`LICENSE` 参照)。Holodex の利用規約と TOS に従って利用すること。
