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

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
