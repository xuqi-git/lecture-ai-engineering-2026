# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：
  - **クライアント無変更での拡張と名前空間**：`app/mcp_servers.json` に `fetch`（`uvx` による stdio 起動）と `aws`（Streamable HTTP の URL 接続）を追記するだけで、エージェント本体を変えずに公開ツールが 1 個 → 2 個 → 7 個へ増えた。AWS サーバーはもともとツール名に `aws___` を持つため、クライアント側の `prefixed("aws")` と合わさって `aws_aws___search_documentation` のように二重接頭辞になった。
  - **ツール増加によるトークン増加の実測**：同じ `gemini-3.5-flash-lite`・モデル応答 2 回でも、入力トークン数は STEP 2（1 ツール）715 tokens → STEP 3（2 ツール）2,230 tokens → STEP 4（7 ツール、AWS 側の詳細な英語ツール説明文を含む）6,359 tokens と大きく増加した。不要な MCP サーバーを常時つなぐと毎回のコンテキスト消費とコストに直結することを実測で確認できた。
  - **安全性と既定動作**：STEP 3 の実行ログで `fetch` サーバーが対象ページ取得前に `robots.txt` を確認しリダイレクトを追う挙動を直接確認できた。また STEP 4 のような外部 URL 型サーバーは検索クエリが外部へ送信されるため、機密情報を扱う用途では接続先の信頼性と送信範囲の制御が不可欠だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装（あわせて基礎の `get_lecture_summary` も公開して動作確認済み）
- やったこと：
  1. `app/tools.py` に第3回で作成した確認問題ツール `make_quiz(lecture: int)` を追加した。`data/glossary.json` に存在する回を動的に集計し、1 未満または用語集に存在しない回（例：`lecture=99`, `0`, `-1`, `5`）が渡された場合は例外を送出せず、理由と「クイズを作れる回: 1, 2, 3, 4, 6」を分かりやすい日本語メッセージとして `return` で返すように実装した。
  2. `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)`（基礎）と `server.tool()(tools.make_quiz)`（実装）を登録した。エージェント側（`app/mcp_agent.py`・`app/mcp_servers.json`）は一切変更していない。
  3. `--list-tools` でツール一覧が増えたことを確認したうえで、`--trace` で以下 4 パターンを実測し、さらに範囲外（第99回）を `raise ValueError(...)` に変えた対照実験を行って `return` と `raise` の挙動差を比較した。
  4. `tests/test_tools.py` と `tests/test_mcp_server.py` に `make_quiz`（正常回・範囲外回）・`get_lecture_summary`・MCP ツール公開のオフライン単体テスト 6 件を追加し、`uv run pytest -q` で全 27 件通過を確認した。
- 結果：
  - **ツール自動発見（エージェント無変更）**：`uv run python -m app.mcp_agent --list-tools` で `モデルに見えているツール: 9 個` となり、`glossary_search_glossary` に加えて `glossary_get_lecture_summary` と `glossary_make_quiz` が自動認識された。
  - **基礎確認（`get_lecture_summary`）**：質問「第2回では何を学びますか？」に対し `[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、ファインチューニングと LoRA/QLoRA の要点を回答（入力 6,188 / 出力 208 tokens / モデル応答 2 回）。
  - **実装・正常回（`make_quiz`, 第2回）**：質問「第2回のクイズを作って」に対し `[tool call] glossary_make_quiz({'lecture': 2})` → `[tool return]` で `QLoRA` の問題と定義 JSON を返し、回答を作成（入力 5,778 / 出力 73 tokens / モデル応答 2 回）。
  - **実装・範囲外比較（第99回：`return` vs `raise ValueError`、同一 3 サーバー条件）**：
    - `return` 版：`[tool return] glossary_make_quiz -> 第99回の用語は用語集にありません。クイズを作れる回: 1, 2, 3, 4, 6…`（入力 5,705 / 出力 81 tokens / モデル応答 2 回）。モデルは実際にクイズを作れる回（第1・2・3・4・6回）を正確にユーザーへ案内した。
    - `raise ValueError(...)` 対照実験：`[tool error] glossary_make_quiz -> Error executing tool make_quiz`（入力 5,686 / 出力 105 tokens / モデル応答 2 回）。MCP Python SDK（`mcp/server/mcpserver/tools/base.py`）が一般例外を `UnexpectedToolError` として汎用文言にマスクしたため、関数内に書いた詳細理由と有効回一覧がモデルに届かず、モデルは「例えば第1回〜第10回など」と存在しない回を含む推測回答をした。
  - **テスト結果**：`uv run pytest -q` → `27 passed in 2.09s`（既存 21 件＋新規 6 件、すべてオフライン・API キー不要）。
- 気づき・疑問：
  - **MCP における `return` と `raise` の本質的な違い**：単に `[tool return]` と `[tool error]` のラベルが違うだけでなく、MCP Python SDK は通常の Python 例外を「サーバー内部の予期しないクラッシュ」とみなして詳細メッセージをクライアントから隠蔽（マスク）する。そのため、想定内の入力範囲外やデータ欠損を `raise ValueError` で処理すると、モデルが原因や代替候補（有効な回番号）を知れずハルシネーションを誘発する。想定内の業務エラーは `return` で構造的・具体的に返し、例外は本当に復旧不能な障害に限定すべきだと実測から学んだ。
  - **データの整合性と制約**：`data/lectures/` には `01`〜`07` がある一方、`data/glossary.json` には第 5 回・第 7 回の用語が未登録である。ハードコードで「1〜6回」と書くのではなく実行時に用語集から有効回を集計したおかげで、第 5 回や第 99 回でも事実と矛盾しない案内ができた。なお、本ツールの範囲外メッセージは自由文だが、より多くのクライアントと連携する場合は JSON 形式でエラーコードと候補一覧を返す設計も検討余地がある。
