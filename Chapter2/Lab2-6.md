# 課題2.6: 出題範囲の確認

**重要**

本確認に含まれる元となるページや内容は、常に変更される可能性があります。最新の情報をあなたの責任を以て確認してください。

1. ブラウザで https://www.cncf.io/certification/ckad/ にアクセスし、プログラムの説明に目を通してください。

2.	「Exam Resources」セクションで、Curriculum Overview とCandidate Handbook を新しいタブで開きます。どちらも受験前に読み、理解しておく必要があります。

3.	 Curriculum Overviewタブに移動 します。試験の さまざまなバージ ョンの関連情報の リン クが表示 されるはずです。CKAD_Curriculum_V1.25.1.pdf のように、最新バージョンを選択します。表示されるバージョンは異なる場合があります。
PDF を表示する新しいページが表示されるはずです。

4.	ドキュメントに目を通しましょう。Understand Services のような Understand という用語は、単にその存在を知っているだけでは十分ではないことを認識しておいてください。この場合、作成、更新、トラブルシューティングの意味も含んでいると考えてく
ださい。

5.	Application Design and Build のセクションを確認しましょう。演習を見直すと、マルチコンテナ Pod の設計など、これらのステップのいくつかをカバーしていることがわかります。繰り返しますが、このドキュメントは本書とは別に変更されることに注意し
てください。オンラインドキュメントに変更がないか確認するのは、あなたの責任です。不定期に変更される可能性があります。


<br>
![chap2-7](/uploads/041dc6f9c5a4fbab25c6c1a4a8fe30d5/chap2-7.png)

<br>

6.	Candidate Handbook タブに移動します。試験を受ける前に、この文書全体を読み、理解することが強く推奨されます。繰り返しますが、この文書は、本書とは別に変更されることにご注意ください。オンライン上の文書に変更がないか確認するのは、あなたの責任です。不定期に、予告なく変更されることがあります。

7.	ドキュメント内の Important Instructions: CKA and CKAD セクションを探します。このセクションに目を通し、v1.27 など試験用の現在の Kubernetes のバージョンを確認し、Resources allowed during exam のセクションを見つけます。

8.	試験中に使用できるドメインとサブドメインは、いくつかの条件が明記されているので注意してください。

<br>
![chap2-8](/uploads/2f91d3429ee3c0688a678365e551f2a1/chap2-8.png)

<br>

9.	許可されたリソースから良い YAML の例を検索しましょう。良いページがどのように見えるかを知りましょう。試験中、あなたは安全なブラウザを使用することになります。既存のブックマークがあるはずですが、必要な数より多いかもしれません。そのページをすぐに再認識することで、時間を節約できます。受験する試験のバージョンで動作することを確認しましょう。


10.	タイマーを使って、各項目を作成し検証するのにかかる時間を確認します。もう一度、各ステップをどれだけ速く完了できるか試してみてください。  

- nginx イメージの新しい Pod です。すべてのコンテナが稼働し、Ready status ステータスが表示されています。
- nodePort として Pod を公開する新しい Service で、前のステップで設定した動作する Web サーバーに対応します。
- nginx:1.11-alpine イメージを実行するように Pod を更新し、nodePort を介して Web サーバーを表示できることを再確認
します。

11.	コースの tarball に含まれるarchitecture-review1.yamlファイルを検索して使用します。コース番号などのパスは、以下の例のものと異なる場合があります。find の出力を使用します。Pod が動作しているかどうかを判断します。遭遇する可能性のあるエラーを修正します。が kubectl describe コマンドが役に立つことがあります。
```
student@cp:~$ find $HOME -name architecture-review1.yaml

<some_long_path>/architecture-review1.yaml
^^I

student@cp:~$ cp <copy-paste-from-above> .

student@cp:~$ kubectl create -f architecture-review1.yaml
```

12.	次のセクションに進む前に、レビューの一部として作成した Pod や Service を削除してください。たとえば、次のようになります。
```
student@cp:~$ kubectl delete -f architecture-review1.yaml
```


以上

[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/tree/main)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

