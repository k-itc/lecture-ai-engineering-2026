# 第6回 解答

## 演習

- STEP 1 のツールの名前 : glossary_search_glossary
- STEP 2 の [tool call] : glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call] : fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call] ：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：
  - MCP を用いることで、エージェント本体のコードを一切変更することなく、`app/mcp_servers.json` に設定を追加するだけで新しいツール（ローカルコマンド起動型および外部リモート URL 接続型）を拡張できる。
  - 各サーバーのツール名に `[サーバー名]_[ツール名]` の形式でプレフィックスが付与されるので、複数サーバーが存在しても名前衝突が防止される。


## 宿題

- 取り組んだレベル : 実装
- やったこと :
  app/mcp_server.py に make_quiz ツールを追加して MCP サーバー経由で公開した。講義回（lecture）が範囲外（1〜13以外）の場合のエラーハンドリングを実装し、return でメッセージを返した場合と raise で例外を発生させた場合の差異を --trace で比較・検証した。
- 結果 :
  - return の場合は [tool return] にエラー説明が含まれ、モデルがその内容（1〜13回であること）を理解してユーザーに具体的な代替案を案内できた。
  - raise の場合は [tool error] となり、サーバー側のスタックトレースログに記録され、モデルには失敗状態のみが伝わり抽象的な応答となった。
  - uv run pytest -q を実行し、全21件のテストが通過（21 passed）することを確認した。
- 気づき・疑問 : 
  - バリデーションエラーなど、モデルに理由を把握させて適切な対話や回復を促したいケースでは、例外を投げるよりも return でエラー理由をわかりやすく返す設計が有効である。
