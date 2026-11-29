# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[search_materials]
- STEP 2 の [tool call]：[glossary_search_glossary]
- STEP 3 の [tool call]：[glossary_search_glossary], [fetch_fetch]
- STEP 4 の [tool call]：
glossary_search_glossary

fetch_fetch

aws_aws___read_documentation

aws_aws___search_documentation

aws_aws___list_regions

aws_aws___get_regional_availability

aws_aws___retrieve_skill

- 気づき・疑問：3種類のMCPサバーについて学んだ。

現在エージェントに接続されている3つのMCPサーバー（計7つのツール）の概要は以下の通りです。

### 3つのMCPサーバーの比較

| サーバー名 | 起動・接続コマンド / URL | サーバーの種類と通信方式 | 提供されるツール（計7個） |
| :--- | :--- | :--- | :--- |
| **`glossary`** | `uv run python -m app.mcp_server` | **ローカルのカスタムサーバー（stdio）**<br>自身のプロジェクト環境内でローカルのPythonコードを直接起動するタイプです。 | 1. `glossary_search_glossary` |
| **`fetch`** | `uvx mcp-server-fetch==2026.11.11 --no-readability-js` | **外部パッケージのローカル実行（stdio）**<br>PyPI上の公式パッケージを `uvx` で一時環境にダウンロード・実行するタイプです。 | 2. `fetch_fetch` |
| **`aws`** | `https://knowledge-mcp.global.api.aws` | **リモートホスト型サーバー（HTTPS / Streamable HTTP）**<br>AWS側でホスティングされているクラウド上のサーバーにHTTPS経由で直接接続するタイプです。 | 3. `aws_aws___read_documentation`<br>4. `aws_aws___search_documentation`<br>5. `aws_aws___list_regions`<br>6. `aws_aws___get_regional_availability`<br>7. `aws_aws___retrieve_skill` |

---

### 各サーバーの特徴

* **`glossary`（自作・ローカル型）**
  * プロジェクトの仮想環境（`uv run`）を使って子プロセスとして起動し、講座（AIE2026）固有の用語集を検索するツールを提供します。
* **`fetch`（既製品・一時実行型）**
  * プロジェクトの依存関係を汚さないよう `uvx` を使って隔離されたキャッシュ環境から起動し、指定されたURLのWebページを取得してMarkdownに変換するツールを提供します。
* **`aws`（クラウド・リモート接続型）**
  * ローカルでプロセスを立ち上げず、AWSが公開しているエンドポイントへネットワーク経由で接続し、AWSドキュメントの検索・閲覧やリージョン情報の取得など5つのツールを提供します。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展 発展
- やったこと：DevinのMCPの設定の仕方を調べた
- 結果：

app/mcp_servers.json と Devin はどちらも mcpServers 形式をベースにしつつ、app/mcp_servers.json はローカルスクリプトから単一ファイルを読み込むシンプル構成なのに対し、Devin は UI 管理や共有・ローカル（.local.json）・ユーザー設定の階層化、認証管理、組織・権限管理などを備えている点が異なる。

# MCP設定の比較：`app/mcp_servers.json` vs Devin

第6回の演習・課題で扱う `app/mcp_servers.json` と、**Devin**（Web UI / Devin CLI）における MCP サーバー設定の違いをまとめた比較表です。

## 設定ファイルの比較表

| 比較項目 | `app/mcp_servers.json`（第6回） | Devin（Web UI / Devin CLI） |
| :--- | :--- | :--- |
| **基本スキーマ** | `"mcpServers"` 配下に `command` / `args` / `env` または `url` を記述 | 基本は `"mcpServers"` 形式（CLI では `.devin/mcp_config.json` 等、プラグイン等では `.mcp.json` も利用） |
| **設定の配置・階層** | `app/mcp_servers.json` の単一パスを直接読み込み | プロジェクト共有（`.devin/mcp_config.json`）、個人・秘匿用（`.devin/mcp_config.local.json`）、ユーザー共通（`~/.config/devin/mcp_config.json`）など階層マージに対応 |
| **設定方法・UI** | JSON ファイルを直接編集して `mcp_agent.py` から起動・接続 | Web UI（`Customize → MCPs` / マーケットプレイス等）での追加・管理に加えて、CLI の JSON 設定ファイルでも管理 |
| **認証・シークレット** | `env` やシェル環境変数で自前管理 | OAuth / 接続管理や、Git 管理外の `.devin/mcp_config.local.json` 分離など運用しやすい仕組みを提供 |
| **権限・ガバナンス** | 制限なし（接続したサーバーのツールをそのまま利用） | 個人／組織・エンタープライズ単位のスコープや許可ポリシー・承認フローなどを扱える |
| **接続・トランスポート** | `url` または `StdioTransport` を使い、`mode="legacy"` で接続 | `stdio`・HTTP（Streamable HTTP）・SSE などをプラットフォーム／CLI 側で吸収 |



- 気づき・疑問：


`app/mcp_servers.json` と Devin はどちらも `mcpServers` 形式をベースにしつつ、`app/mcp_servers.json` はローカルスクリプトから単一ファイルを読み込むシンプル構成なのに対し、Devin は UI 管理や共有・ローカル（`.local.json`）・ユーザー設定の階層化、認証管理、組織・権限管理などを備えている点が異なります。