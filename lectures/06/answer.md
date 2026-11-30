# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  - `aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})`
  - `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})`
- 気づき・疑問：
  - 第5回までのエージェントでは `search_glossary` だった関数が `glossary_search_glossary` としてモデルに渡り、引数の定義には `"title": "Query"` が加わっていた。
  - サーバーを足すたびに、モデルに見えるツールは 1 個 → 2 個 → 7 個と増えた。入力トークンも STEP 2 の 715 から、STEP 3 で 2,230、STEP 4 で 11,148 に増えた。ツールを足すほどコンテキストを使うので、必要なサーバーだけを足すべきだと感じた。
  - STEP 3 では、fetch がページを取得する前に robots.txt を確認し、リダイレクト先の intro.md を読んでいた。
  - STEP 4 では、最初の日本語での検索で S3 のメタデータ照会のスキルが用いられ、そのあとモデルが英語の検索語と `topics` を指定して検索し直していた。
  - 疑問：悪意のあるサーバーが説明文に悪意のある指示を仕込んだとき、クライアント側で防ぐ方法はあるのか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：普段使っている Claude Code の公式ドキュメントで MCP サーバーの設定方法を調べ、演習の `app/mcp_servers.json` と4項目で比べた。
  - 調べた日：2026-11-30
  - 参照した公式ドキュメント：
    - Connect to MCP servers（クイックスタート）：https://code.claude.com/docs/en/mcp-quickstart
    - MCP リファレンス：https://code.claude.com/docs/en/mcp
  - 手元で確かめたこと：Mac の `~/my-project/test` で `claude mcp add --transport http aws https://knowledge-mcp.global.api.aws` を実行した。`claude mcp list` で `aws: https://knowledge-mcp.global.api.aws (HTTP) - ✔ Connected` と表示され、URL で接続できることを確かめた。
- 結果：
  | 調べること | 演習の `app/mcp_servers.json` | Claude Code |
  |---|---|---|
  | 設定を書く場所 | `app/mcp_servers.json`（`app/mcp_agent.py` が読む） | `claude mcp add` コマンドで登録する。ファイルに書く場合は、プロジェクト直下の `.mcp.json`、または `~/.claude.json` |
  | コマンドで起動する書き方 | `"command": "uv"`, `"args": ["run", "python", "-m", "app.mcp_server"]` | 同じく `command` と `args`（環境変数は `env`）。`"type": "stdio"` は省略できる。コマンドなら `claude mcp add glossary -- uv run python -m app.mcp_server`（`--` 以降がサーバーを起動するコマンド） |
  | URL で接続する書き方 | `"aws": {"url": "https://knowledge-mcp.global.api.aws"}` | `"type": "http"` と `url` を書く。`type` がないと stdio とみなされ、エラーになって読み込まれない。コマンドなら `claude mcp add --transport http aws https://knowledge-mcp.global.api.aws`。トークンは `headers` か `--header` で渡す |
  | 有効になる範囲 | このリポジトリのエージェントだけ | 3つのスコープから選ぶ。local（既定。自分だけ・このプロジェクトだけ、`~/.claude.json`）、project（リポジトリを使う全員、`.mcp.json`）、user（自分だけ・すべてのプロジェクト、`~/.claude.json`）。同じ名前があれば local → project → user の順に優先される |

  演習の設定を Claude Code の `.mcp.json` に書き直すと、`aws` に `"type": "http"` を足すだけで済む。
```json
{
  "mcpServers": {
    "glossary": {
      "command": "uv",
      "args": ["run", "python", "-m", "app.mcp_server"]
    },
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch==2026.11.11", "--no-readability-js"]
    },
    "aws": {"type": "http", "url": "https://knowledge-mcp.global.api.aws"}
  }
}
```
 
- 気づき・疑問：
  - `mcpServers` の下にサーバー名を並べ、`command` と `args` を書く形は演習とほぼ同じだった。大きな違いは URL での接続で、演習では `url` だけでよかったが、Claude Code では `"type": "http"` が要る。
  - `~/my-project/test` で実行したのに、local スコープの登録先は `[project: /Users/aobayoshida/my-project]` だった。サブフォルダで実行しても、サーバーはリポジトリのルート単位で登録される。
  - `claude mcp list` には、CLI で追加していない claude.ai のコネクタ（Gmail、Google Drive など）も並び、接続中のサーバーは全部で 10 個あった。自分で足した覚えのないサーバーもツールとして読み込まれるので、ツールの数は思ったより多くなりやすいのかもしれない。
  - Claude Code は、project スコープ（`.mcp.json`）のサーバーを初めて使うときに承認を求める。クローンしたリポジトリが、本人の同意なしにプロセスを起動できないようにするためであると考えられる。これは、演習の補足にあった「信頼できるサーバーかを確かめてから足す」と同じ考え方だと感じた。
  - 公式ドキュメントにも、接続したサーバーごとにツール名などがコンテキストを使うので、使わないサーバーは外すとよいと書かれていた。これは演習でサーバーを足すたびに入力トークンが増えたことに由来すると考えられる。
  - 疑問：演習の `mcp_agent.py` は、設定ファイルに書いたサーバーを承認なしで起動していた。自作のエージェントでも、Claude Code のように初回の承認を挟むべきなのか。