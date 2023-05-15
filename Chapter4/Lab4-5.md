# 課題4.5: ポッドリソースの制限と要件の設定

**1. vish/stress イメージを実行する新しいポッドを作成します。YAML stress.yaml ファイルは、コースの tarball に含まれています。**

[stress.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter4/Labfiles/stress.yaml)

**2. cpノードとworkerノードでtopコマンドを実行します。1つのノード、workerのCPUの大部分を消費しているstressコマンドが見つかるはずです。q を使用して top を終了します。デプロイメントを削除します。**

**3. stress.yamlファイルを編集し、以下の制限と要求を追加します。**
```
student@cp: ̃$
```
![Chap4-8](/uploads/452526bb8299ac21de457895b49ef4b1/Chap4-8.png)

**4. デプロイメントを再度作成します。Podのステータスを確認します。OOMKilled ステータスが表示され、再起動の回数が増加していることが確認できるはずです。再起動の初期にポッドを検出すると、ステータスが「実行中」になる場合があります。十分な時間待つと、CrashLoopBackOffが表示されるかもしれません。**
```
student@cp: ̃$ kubectl get pod stressmeout-7fbbbcc887-v9kvb


NAME                           READY   STATUS      RESTARTS   AGE
stressmeout-7fbbbcc887-v9kvb   0/1     OOMKilled   2          32s
```

**5. デプロイメントを削除し、編集します。制限: パラメータを変更して、Pod が実行できるようにしますが、余分なリソースが増え過ぎないようにします。メモリ制限をstressコマンドで要求される値に正確に設定してみてください。
cpノードでPodを実行させるため、リソース不足でkube-apiserverが再起動するなどの問題が発生する可能性があります。また、kubernetes.io/hostnameの内蔵ラベルを使用するために、nodeSelectorを追加します。**
```
student@cp: ̃$ kubectl delete -f stress.yaml
```
```
student@cp: ̃$ vim stress.yaml
```
![Chap4-9](/uploads/571536a251dc1c5a9ae144a45e4e5a37/Chap4-9.png)

[stress.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter4/Labfiles/stress-2.yaml)

**6. デプロイメントを作成し、Podがエラーなく実行されることを確認します。topを使用して、stressコマンドがノードの1つで実行されていることを確認し、Podの詳細を表示して、CPUとメモリの上限が使用されていることを確認します。また、kubectl describe nodeコマンドを使用して、cpとワーカーノードが使用しているリソースを表示します。コマンドの詳細は省略されています。これまでの手順でコマンドを把握するようにしてください。**

**7. 制限やリクエストをノードのリソースよりも高い数値に変更し、コンテナやポッドの処理方法を評価します。リソースが完全に割り当てられるまで、しばらく時間がかかる場合があります。**

**8. 終了後、stressmeoutの展開を削除します。**
```
student@cp: ̃$ kubectl delete deploy stressmeout


deployment.apps "stressmeout" deleted
```

<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter4/Lab4-6.md)

