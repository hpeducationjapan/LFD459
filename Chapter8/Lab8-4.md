# 課題8.4: 出題範囲の確認

**重要**

本確認に含まれる元となるページや内容は、常に変更される可能性があります。最新の情報をあなたの責任を以て確認してください。

カリキュラム概要にある CKAD の出題範囲リストを再確認し、この章で取り上げたトピックの参考にしてください

- API の非推奨の理解
- 提供されたツールを使った Kubernetes アプリケーションの監視
- Kubernetes でのデバッグ

まず、必要なファイルやプロセスをすべて理解することに集中しましょう。必要な YAML サンプルのブックマークがあり、各ステップを素早く完了し、各オブジェクトが適切に実行されていることを確認できるまで、レビューを繰り返します。

**1. troubleshoot-review1.yamlファイルを検索して、Deployment を作成するために使用します。create コマンドは失敗します。  
ファイルを編集して、単一の Pod が問題なく少なくとも 1 分間実行されるように問題を修正します。修正すべき点はいくつかあります。**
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

[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

