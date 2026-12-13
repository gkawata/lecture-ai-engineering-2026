# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP 1 は合格、STEP 2 は不合格（出典と根拠の回のルール）、STEP 3 は合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：2つの run で値が異なっていた条件は agentのinstructions のみであり、検索結果自体にはページ番号が含まれていた。したがって、原因は出典（ページ番号）の記載に関する指示を削除したことにある。
- 気づき・疑問：最終出力だけを見ると「検索（Retrieval）が失敗したのか」「LLMの指示従順性（Generation）の問題か」が切り分けにくいが、MLflow のトレース（Span）とパラメータ比較（instructions_sha）を組み合わせることで、検索ツール自体は正しくページ番号を返しており、プロンプト変更が原因であることを即座に特定できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展 実装
- やったこと：
複数ページの出典抽出（check_answer）:
第2回・PDF p.51, p.52 のように複数ページが並記された出典から、すべての (講義回, ページ番号) の組み合わせを漏れなく抽出するよう正規表現を拡張しました。

新規ゲート判定ルールの追加（cited_pages_retrieved）:
回答内で引用されたすべてのページが、その質問の検索ツール結果（retrieved）に実際に含まれているか（cited.issubset(retrieved)）を検証するルールを追加しました（検索されていないページの引用や出典なしは False）。

表示名の登録（CHECK_NAMES）:
レポート出力用の表示名として "cited_pages_retrieved": "出典のページ" を追加しました。

単体テストの追加（tests/test_gate.py）:
複数ページの正常系・未検索ページの異常系・出典なしのケースを検証するテストを追加し、全28件のテストがパスすることを確認しました。


- 結果：

un --with mlflow==3.18.0 python -m app.gate --name ルールを追加
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット c3cacf5（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 4.44s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  モデルが混み合っています（503）。少し待ってから再実行してください。（30 秒待って再実行します）
  lec01-5steps   出典 ✓  出典のページ ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・1.9 秒）
  モデルが混み合っています（503）。少し待ってから再実行してください。（30 秒待って再実行します）
  lec02-lora     出典 ✓  出典のページ ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・1.9 秒）
  lec03-loop     出典 ✓  出典のページ ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・3.6 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 2.5 秒・中央値 1.9 秒・最大 3.6 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: ルールを追加）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000


MLFlowからの結果

gate_result.json
7.89KB
Path: file:///workspaces/lecture-ai-engineering-2026/.cache/mlflow/artifacts/ef00ed6b7d9b44df94832d17ccd55bae/artifacts/gate_result.json
{
  "fingerprint": {
    "model": "gemini-3.5-flash-lite",
    "instructions_sha": "b922c00126d0",
    "tools_sha": "a56c8c139d05",
    "index_sha": "600d7a3633d8",
    "embedding_model": "gemini-embedding-001 (768次元)",
    "rag_top_k": 5,
    "eval_set": "data/eval/lec08_regression.jsonl v1",
    "eval_set_sha": "c30b872a05e2",
    "judge": "ルール判定（LLM 採点なし）"
  },
  "rounds": [
    [
      {
        "id": "lec01-5steps",
        "question": "第1回で説明された、AIエンジニアリングの5つの工程を教えてください。",
        "answer": "第1回で説明されたAIエンジニアリングの5つの工程は以下の通りです（第1回・PDF p.34、p.54）。\n\n1. **問題設定**\n   - 入力と出力を決める\n   - 評価方法を決める\n   - 実現性・価値を見積もる\n2. **データ収集**\n   - 学習・評価データを用意する\n   - データの流れを設計する\n3. **モデル学習**\n   - モデルの選択・適応を行う\n   - ううまくいかない原因の切り分けを行う\n4. **デプロイ**\n   - 使える形で公開する\n   - システム構成・負荷対策を行う\n5. **改善**\n   - 運用状況の監視を行う\n   - 自動テスト・反映を行う\n   - MLOpsを活用する\n\nAIエンジニアリングはモデルを作るだけでなく、これら5つの工程の繰り返し（結果を見て前の工程に戻る改善サイクル）を行います（第1回・PDF p.34）。",
        "checks": {
          "citation": true,
          "cited_pages_retrieved": true,
          "searched": true,
          "no_search_error": true,
          "expected_lecture": true
        },
        "passed": true,
        "search_errors": [],
        "retrieved": [
          [
            1,
            32
          ],
          [
            1,
            34
          ],
          [
            1,
            51
          ],
          [
            1,
            53
          ],
          [
            1,
            54
          ]
        ],
        "searches": 1,
        "requests": 2,
        "input_tokens": 2241,
        "output_tokens": 243,
        "cost_usd": 0.0012798,
        "latency_sec": 1.87,
        "model_version": "gemini-3.5-flash-lite"
     

- 気づき・疑問：検索結果（`retrieved`）と回答中の出典表記を正規表現と集合演算で照合するだけで、LLM を使わずに高速かつ低コストで「ハルシネーション（未検索ページの捏造）」を検知できる点が効果的だと感じた。一方で、ページ番号は検索結果と一致していても「そのページに書かれていない内容を誤って引用している（内容の歪曲）」ケースまではルール判定だけでは防げないため、どこまでをルールベースのゲートで担保し、どこから LLM-as-a-Judge を組み合わせるべきかという境界線に疑問を持った。