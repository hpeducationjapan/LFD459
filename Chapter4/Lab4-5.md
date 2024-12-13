# 課題4.5: Pod のリソースの制限と要件の設定

**1. vish/stress イメージを実行する新しい Pod を作成します。YAML stress.yaml ファイルは、コースの tarball に含まれています。または以下のLinkを参照してください。**

[stress.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Labfiles/stress.yaml)

```
student@cp: ̃$ vim stress.yaml
```
```
student@cp: ̃$ kubectl create -f stress.yaml

deployment.apps/stressmeout created
```



**2. cp ノードとワーカーノードで top コマンドを実行します。1 つのワーカーノードの CPU の大部分を消費しているstress コマンドが見つかるはずです。q を使用して top を終了します。そして Deployment を削除します。**
```
student@cp: ̃$ top

student@worker: ̃$ top 
```
**3. stress.yamlファイルを編集し、以下の制限と要求を追加します。**
```
student@cp: ̃$ vim stress.yaml
```
![Chap4-8](/uploads/452526bb8299ac21de457895b49ef4b1/Chap4-8.png)

[stress.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Labfiles/stress-2.yaml)

**4. Deployment を再度作成して、Pod のステータスを確認します。OOMKilled ステータスが表示され、再起動の回数が増加していることが確認できるはずです。再起動の初期に Pod を参照すると、ステータスがRunning になることがあります。十分な時間待つと、CrashLoopBackOff が表示されるかもしれません。**
```
student@cp: ̃$ kubectl delete deployment stressmeout
```
```
student@cp: ̃$ kubectl create -f stress.yaml
```
```
student@cp: ̃$ kubectl get pod stressmeout-7fbbbcc887-v9kvb

NAME                           READY   STATUS      RESTARTS   AGE
stressmeout-7fbbbcc887-v9kvb   0/1     OOMKilled   2          32s

※1分程度でRunning→OOMKilledになります。その後CrashLoopBackOff→Restart→Runningを繰り返します
```

**5. Deployment を削除し、編集します。limits: パラメータを変更して、Pod が実行できるようにしますが、余分なリソースが増え
過ぎないようにします。メモリ制限を stress コマンドで要求される値に正確に設定してみてください。  
cp ノードでの Pod の実行を許可しているため、リソース不足で kube-apiserver が再起動するなどの問題が発生する可能性があります。そのため、kubernetes.io/hostname の内蔵の Label を使用するように nodeSelector を追加します。**
```
student@cp: ̃$ kubectl delete -f stress.yaml
```
```
student@cp: ̃$ vim stress.yaml
```
![Chap4-9](/uploads/571536a251dc1c5a9ae144a45e4e5a37/Chap4-9.png)

[stress.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Labfiles/stress-3.yaml)

**stress.yaml内のnodeSelectorの変更を忘れずに**
```
spec:  
  nodeSelector:  
        kubernetes.io/hostname: setX-worker #<<-- EDIT to be YOUR worker hostname  

```
**6. Deployment を作成し、Pod がエラーなく実行されることを確認します。top を使用して、stress コマンドがノードの 1 つで実行されていることを確認し、Pod の詳細を表示して、CPU とメモリの制限が使用されていることを確認します。また、kubectl describe node コマンドを使用して、cp とワーカーノードが使用しているリソースを表示します。コマンドの詳細は省略されています。これまでの手順を使って、それぞれのコマンドの詳細を把握するようにしてください。**
```
student@cp: ̃$ kubectl create -f stress.yaml
```
**7. limits や requests をノードのリソースよりも高い数値に変更し、コンテナや Pod の処理方法を評価します。リソースが完全に割り当てられるまで、しばらく時間がかかる場合があります。**

**8. 終了後、stressmeout の Deployment を削除します。**
```
student@cp: ̃$ kubectl delete deploy stressmeout

deployment.apps "stressmeout" deleted
```

<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Lab4-6.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

