# 課題8.4: ドメインレビュー

**非常に重要**

このレビューのソースページや内容は、いつでも変更される可能性があります。その場合は、お客様の責任において最新の情報をご確認ください。

カリキュラムの概要にあるCKADのドメインリストを再確認し、この章で取り上げたトピックのいくつかを見つける。

- APIの非推奨を理解する
- 提供されたツールを使ってKubernetesアプリケーションを監視する。
- Kubernetesでのデバッグ

まず、必要なファイルやプロセスをすべて理解することに集中しましょう。必要なYAMLサンプルのブックマークがあり、各ステップを素早く完了し、各オブジェクトが適切に実行されていることを確認できるまで、レビューを繰り返します。

**1. troubleshoot-review1.yaml ファイルを検索して、デプロイメントを作成するために使用します。create コマンドは失敗します。ファイルを編集して、単一のポッドが問題なく少なくとも 1 分間実行されるように問題を修正します。修正すべき点はいくつかあります。**
```
student@cp: ̃$ kubectl create -f troubleshoot-review1.yaml


<Fix any errors found here>
```
修正すると、このようになります。
```
student@cp: ̃$ kubectl get deploy igottrouble


NAME          READY   UP-TO-DATE   AVAILABLE   AGE
igottrouble   1/1     1            1           5m13s
```

**2. このレビュー中に作成されたリソースを削除します。**


<br>
以上  

[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26)

