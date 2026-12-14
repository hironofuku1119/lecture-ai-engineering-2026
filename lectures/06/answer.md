# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
1. glossary_search_glossary
2. glossary_get_lecture_summary
3. fetch_fetch
4. aws_aws___read_documentation
5. aws_aws___search_documentation
6. aws_aws___list_regions
7. aws_aws___get_regional_availability
8. aws_aws___retrieve_skill
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：
私はまだCI/CDについて詳しくないのですが、今回のような確認コマンドを整理して、結果の読み取りとテストも一緒にスクリプト化して確認するというのがCI/CDの基本なのかもしれないとやっと知識が繋がりました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：用語集のMCP サーバーにもう一つツールを追加する。
- 結果：[tool call]   glossary_get_lecture_summary({'lecture': 2})が増えた。
- 気づき・疑問：
昔に、MCPがコンセントの差込口を増やすマルチタップに似ているという話を聞いたことがあったのですが、やっとそのイメージが少し繋がった感覚があります。
電源on/offをスイッチで切り替えられるタイプのマルチタップがあると思うのですが、直感的にはあのイメージに近いのかもしれないと気づけました。
APIが一本ずつ差し込みハブ等で繋ぐイメージだと考えた時、確かに比較してみると、MCPはもう少し複数の口を開けられるマルチタップ的なイメージがあるように思えます。
MCPは知識がない状態で使うと危険という話も同時に聞いた記憶があったのですが、その繋げる口のイメージの違いや設定によって口がある状態のままでon/offを切り替えられるイメージを考えてみて、当時にも注意喚起されていた通り、確かに注意するべきポイントはおさえておくべきだと感じました。
また、疎結合を重視して全体を作る時に、APIファーストで考えるという設計思想があったと思うのですが、MCPはその思想を使うなら重要な技術だと気づきました。