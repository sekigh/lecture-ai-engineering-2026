# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（手元のパソコン）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=google:gemini-3.5-flash-lite`）：

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 |この講座の修了条件を教えてください。コンペティションへの参加は必須ですか？ |〇|正しい検索内容が抽出できていて回答に根拠として採用できている|
| 2 |第九回の演習で使うindexファイルが収集している講義回の範囲は？|△|index化された検索対象の文章には、回答に関する明確な記載がないが、検索された文章の出典を示す講義回からは類推できる|
| 3 |agent-subagentとmulti-agentの違いと、使われる時の長所短所を説明して。|〇|検索で抽出した文章群に、回答の根拠となる文章があり、それを回答に使えている |

- 原因がありそうなところ（一言）：検索された文章に回答に関する明確な記載がない場合は、回答にその旨記述しながらも、別途、確固たる証拠がある場合は、可能性がある事柄は記述してもよい
- 失敗の分類と件数：失敗の分類は、「確固たる証拠がある場合は、可能性がある事柄は記述してもよい」である。件数は１

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：
　・変更前："When the keyword_search or vector_search tool is available, always use it before answering "
    "to reference relevant course material.\n"
　・変更後："When the keyword_search and vector_search tool are available, always use them before answering "
    "to reference relevant course material.\n"
- 比べた質問：「第九回の演習で使うindexファイルが収集している講義回の範囲は？」

- 変更前の回答（要点）とトレースの `prompt=`：（回答の要点）質問「index ファイルが具体的にどの講義回の範囲を収集しているか」についての詳細な記載は見つからないとの回答。深く調べれば、多くの講義回を出展元である文章が検索されるので、多くの講座回数を収集していることが分かるはず。それを見過ごしている。（トレースの`prompt=e8bc154203bc`）
- 変更後の回答（要点）とトレースの `prompt=`：（回答の要点）第四回講義で使った演習の検索対象範囲が「第1〜3回の本講義資料」であるのをそのまま使って、ハルシネーションを起こしている。（トレースの`prompt=ba63ef1e4d9e`）
- 違い（変わらなかった場合も、そのまま書く）：変更した_ANSWER_RULESは、keyword searchだけではなく、必ずvector searchも使うことを明確に指示したが、回答結果は、改悪となった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル： 実装
- 仮説（実装）：作成した20問の内訳は、「手順を聞く」6問、「回をまたぐ」7問、「数字や期限を訊く」4問、「条件が付く」3問である。Open-Quriの回答の評価結果は、「手順を聞く」〇が4/6、△が2/6、「回をまたぐ」〇が1/7、✖が6/7、「数字や期限を訊く」〇が4/4、「条件が付く」〇が2/3、✖が1/3である。「回をまたぐ」が極端に不合格率が高く、これを改善の対象として取り上げる。原因の仮説としては、keyword searchは使っているが、文脈の類似性を検出するvector serachがほとんど使えていない。「回をまたぐ」質問には、文脈の類似性を検出することが必要との仮説を設定し、_ANSWER_RULESで、vector serachをkeyword searchと共に必ず使用するように指示する。以下が、その指示文。
 ・変更前）"When the keyword_search or vector_search tool is available, always use it before answering "
    "to reference relevant course material.\n"
 ・変更後）"Unless significant drawbacks are identified, "
    "always use both keyword_search and vector_search tool before answering to reference relevant course material.\n"
- 結果（発展は、秒数かトークン数の前後も）：「回をまたぐ」7問の質問は以下で、_ANSWER_RULESを変更したのちの結果と共に記述する。
　・質問７：graphを用いた検索結果を、LLMのよる評価手法で、注意すべき項目は？
　　〇→〇：vector searchの使用を明示的に指示しt場合も、結果は同じく〇であり、根拠がある文章を検索出来ている。
　・質問８：Agentの性能評価の方法には、どのようなものがあるか？複数の方法を挙げて、それらの利点や短所を比較せよ。
　　✖→△：vector searchが実行され、講座の内容に従った検出はあったが、根拠となる本命の内容は検出できない。
　・質問９：open-quriの検索対象に、演習・宿題の資料とコードは入っているか？
　　✖→✖：vector searchを強力に指示したが、その検索結果には、根拠となる有効な文章が見つからず、改善しなかった。
　・質問10：open-quriのindex-sqliteのindexingは、講義資料ばかりでなく、演習・宿題資料も含まれるか？：
　　✖→✖　vector searchが実行されたが、index-sqlite化された文章が、演習や宿題の資料・コードを含んでいることを検出し、LLMに認知させるところまでには至らなかった。
　・質問11：第八回の演習・宿題で、open-quriのindex-sqliteのindexingは、これまでの講義回の資料ばかりでなく、演習・宿題資料も含まれるか？：
　　✖→✖：vector searchが追加で使用されたが、状況証拠となる文章から類推した示唆を回答に含むことはしなかった。
　・質問12：デプロイ後のAgentの性能が変化する要因を挙げて。：
　　✖→〇　keyword searchだけしか動作しなかったが、該当の文章を検索できていたので、回答が良くなった。
　・質問13：AWSのgate機能を説明して。：
　　✖→△　vector searchが寄与して、より講義の内容に即した回答に改善した。

- 気づき・疑問：
　・講義・演習・宿題の内容に明示的に記述されていておらず、状況証拠的に類推が立つ、難易度の高い質問は、vector searchで文脈を繋げて、抽出しようとしても、検出は改善しないことが分かった。
　・Open-QuriとOmnicampus Quriに、同じ質問を与えて、得た答えは、Omnicampus版が、格段に良いという印象である。Open-Quriの改善方針を得るのに、良い指標がOminicampus　Quriであるようだ。改善方針を立ててみようと思う。