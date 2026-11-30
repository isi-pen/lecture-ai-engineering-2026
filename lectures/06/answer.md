# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
（1回目）：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
（2回目）：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Versioning" S3 bucket describe or overview'})
- 気づき・疑問：最初の日本語での問い合わせで求めた情報が得られず、次に英語で問い合わせて正しい答えを得ており、モデルが１回目の結果を見て同じツールの引数を変えている。ループの中でツールの結果がモデルに戻るので、このような動作が可能になっていると気づいた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：mcp_server.pyにget_lecture_summaryとmake_quizを公開するコードを追加し、第3回で追加した用語が見つからないメッセージが、モデルにどう伝わるかを--traceで確かめた。
- 結果：--list-toolsではツールが7個から9個になり、glossary_get_lecture_summaryとglossary_make_quizが増えた。mcp_agent.pyとmcp_servers.jsonは宿題では変えていない。用語集に登録がない第5回を指定すると、ツールが呼ばれ、メッセージが戻った。
[tool call]   glossary_make_quiz({'lecture': 5})
[tool return] glossary_make_quiz -> 第5回の用語は見つかりませんでした。
- 気づき・疑問：returnしたメッセージは[tool return]にそのまま出て、2回目のモデル応答に渡った。ただし画面に出る答えはその文そのものではなく、「登録されていないようです」となった。