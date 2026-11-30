# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
- app/mcp_server.py の TODO 行の下に `server.tool()(tools.get_lecture_summary)` を1行追加した
- エージェント側(app/mcp_servers.json, app/mcp_agent.py)は変更していない

- 結果：
- `--list-tools` で、一覧に `glossary_get_lecture_summary` が増えた
- 「第2回では何を学びますか？」と質問すると、`glossary_get_lecture_summary({'lecture': 2})` が呼ばれた。モデルはその戻り値をもとに、ファインチューニングとLoRAについて回答した
- `uv run pytest -q` は 21 passed

- 気づき・疑問：
- エージェントは起動のたびにサーバーへツール一覧を問い合わせるため、サーバー側に1行足すだけで、エージェント側を変えずに新しいツールが使えた
- 最初は `echo` で書き足そうとしたが、画面に表示されるだけでファイルは変わらなかった。変更はエディタで直接書き、`git status` で確認する必要があった
- 疑問: ツールの説明文(docstring)は、モデルがツールを選ぶ判断にどの程度効いているのか。今回は説明文に「第3回では何を学ぶ？のように…」という使い方の例が入っていた