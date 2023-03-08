# 課題3.3: プローブの設定

クライアントのアクセス前に大きなデータセットをロードしたり、複雑なアプリケーションを起動する必要がある場合、readinessProbeを使用することができます。テストが満たされ、成功した終了コードを返すまで、ポッドはクラスタから利用可能になりません。readinessProbeとlivenessProbeはどちらも同じ構文を使用し、名前以外は同じです。readinessProbeが準備完了前にチェックされ、その後再びチェックされない場合、livenessProbeは引き続きチェックされます。
コマンドは成功を意味するゼロの終了値を返し、HTTPリクエストは200から399の範囲の応答コードを返し、3つ目のプローブはTCPソケットを使用するものです。この例では、ファイル/tmp/healthyが作成され、アクセスできるようになったときにゼロの終了コードを返すコマンド、catを使用することにします。

<br>

**1. YAMLデプロイメントファイルを編集し、readinessprobeのためのスタンザを追加します。YAML を扱うときは、空白が重要であることを忘れないでください。インデントは、スタンザやファイル全体のどこに情報が関連づけられるべきかを解析するために使用されます。タブを使わないでください。データの検証に関するエラーが発生した場合は、インデントを確認してください。また、このウェブサイトにファイルを貼り付けて、インデントがJSON値にどのように影響するかを確認することも役立ちます。これは実際にKubernetesがインジェストするものです： https://www.json2yaml.com/ 編集されたファイルもtarballに含まれていますが、イメージ名をレジストリIPアドレスに合うように編集することが必要です。**
```
student@cp:˜/app1$ vim simpleapp.yaml
```

![chap3-3](/uploads/0ea04a8eb2d5c64b3d4cc17face2576b/chap3-3.png)

[simpleapp.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter3/Labfiles/simpleapp.yaml)

<br>

**2. try1のデプロイメントを削除し、再作成します。**
```
student@cp:˜/app1$ kubectl delete deployment try1

deployment.apps "try1" deleted

student@cp:˜/app1$ kubectl create -f simpleapp.yaml

deployment.apps/try1 created

```

<br>

**3. 新しいtry1デプロイメントでは、6つのポッドが参照されるはずですが、利用可能なポッドはゼロと表示されます。これらはすべて、/tmp/healthyが欠落しています。ファイルを作成します。**
```
student@cp:˜/app1$ kubectl get deployment

NAME READY UP-TO-DATE AVAILABLE AGE
nginx 1/1 1 1 19m
registry 1/1 1 1 19m
try1 0/6 6 0 15s

```

<br>

**4. ポッドを詳しく見てみましょう。describeポッドとログを使用して問題を調査します（ログがない場合もあります）。健全性チェックファイルを作成するためのテストとして、try1ポッドのうちの1つを選択します。**
```
student@cp:˜/app1$ kubectl get pods

NAME READY STATUS RESTARTS AGE
nginx-6b58d9cdfd-g7lnk 1/1 Running 1 40m
registry-795c6c8b8f-7vwdn 1/1 Running 1 40m
try1-9869bdb88-2wfnr 0/1 Running 0 26s
try1-9869bdb88-6bknl 0/1 Running 0 26s
try1-9869bdb88-786v8 0/1 Running 0 26s
try1-9869bdb88-gmvs4 0/1 Running 0 26s
try1-9869bdb88-lfvlx 0/1 Running 0 26s
try1-9869bdb88-rtchc 0/1 Running 0 26s


```

<br>

**5.対話形式でbashシェルを実行し、/tmp/healthyファイルをタッチする **
```
student@cp:˜/app1$ kubectl exec -it try1-9869bdb88-rtchc -- /bin/bash

root@try1-9869bdb88-rtchc:/# touch /tmp/healthy

root@try1-9869bdb88-rtchc:/# exit

exit

```

<br>

**6. 少なくとも5秒待って、もう一度ポッドを確認します。プローブが再び実行されると、コンテナはすぐに利用可能と表示されるはずです。既存の /tmp/healthy ファイルを持つポッドは実行され、READY 状態の 1/1 を示すはずです。残りは0/1を表示し続けるでしょう。**
```
student@cp:˜/app1$ kubectl get pods

NAME READY STATUS RESTARTS AGE
nginx-6b58d9cdfd-g7lnk 1/1 Running 1 44m
registry-795c6c8b8f-7vwdn 1/1 Running 1 44m
try1-9869bdb88-2wfnr 0/1 Running 0 4m
try1-9869bdb88-6bknl 0/1 Running 0 4m
try1-9869bdb88-786v8 0/1 Running 0 4m
try1-9869bdb88-gmvs4 0/1 Running 0 4m
try1-9869bdb88-lfvlx 0/1 Running 0 4m
try1-9869bdb88-rtchc 1/1 Running 0 4m

```

<br>

**7. 残りのポッドでファイルをタッチします。各ポッドを更新する簡単な方法として、forループを使用することを検討してください。なお>出力に表示されているのはセカンダリプロンプトを表しており、その文字を入力することはありません。**
```
student@cp:˜$ for name in try1-9869bdb88-2wfnr try1-9869bdb88-6bknl \
> try1-9869bdb88-786v8 try1-9869bdb88-gmvs4 try1-9869bdb88-lfvlx
> do
> kubectl exec $name -- touch /tmp/healthy
> done

```

<br>

**8. プローブがファイルをチェックし、ヘルスチェックが成功するまでには、しばらく時間がかかる場合があります。**
```
student@cp:˜/app1$ kubectl get pods

NAME READY STATUS RESTARTS AGE
nginx-6b58d9cdfd-g7lnk 1/1 Running 1 1h
registry-795c6c8b8f-7vwdn 1/1 Running 1 1h
try1-9869bdb88-2wfnr 1/1 Running 0 22m
try1-9869bdb88-6bknl 1/1 Running 0 22m
try1-9869bdb88-786v8 1/1 Running 0 22m
try1-9869bdb88-gmvs4 1/1 Running 0 22m
try1-9869bdb88-lfvlx 1/1 Running 0 22m
try1-9869bdb88-rtchc 1/1 Running 0 22m

```

<br>

**9. Podが健全であることがわかったので、livenessProbeを使用して、Podが健全であることを追跡したいと思うかもしれません。1つのプローブでポッドが利用可能になったときを判断し、2つ目のプローブで別の場所に移動し、継続的な健全性を確認することができます。
デプロイメントを再度編集します。以下のように、livenessProbeセクションを追加します。今回は、ポート8080に応答するシンプルなアプリケーションを実行するSidecarコンテナをポッドに追加します。名前の前にダッシュ(-)があることに注意してください。また、goproxyは、先ほどのsimpleappのimage:行の前にある-と同じ数のスペースで字下げされています。この例では、7つのスペースになります。**
```
student@cp:˜/app1$ vim simpleapp.yaml

```
![chap3-4](/uploads/c554e0394e598b8323c7b077d9184479/chap3-4.png)

[simpleapp.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter3/Labfiles/simpleapp-2.yaml)

<br>

**10. デプロイメントを削除して再作成します。**
```
student@cp:˜$ kubectl delete deployment try1

deployment.apps "try1" deleted

student@cp:˜$ kubectl create -f simpleapp.yaml

deployment.apps/try1 created

```

<br>

**11. 新しく作成されたポッドを表示します。1つのPodに2つのコンテナがあり、1つだけが実行されていることに気づくでしょう。新しいsimpleappコンテナは/tmp/healthyファイルを持たないので、再び/tmp/healthyファイルに触れるまで利用できない。コンテナの引数に、ファイルを作成するコマンドを含めることができます。以下の出力は、古いポッドが終了するのに少し時間がかかることを示しています。**
```
student@cp:˜$ kubectl get pods

NAME READY STATUS RESTARTS AGE
nginx-6b58d9cdfd-g7lnk 1/1 Running 1 13h
registry-795c6c8b8f-7vwdn 1/1 Running 1 13h
try1-76cc5ffcc6-4rjvh 1/2 Running 0 3s
try1-76cc5ffcc6-bk5f5 1/2 Running 0 3s
try1-76cc5ffcc6-d8n5q 0/2 ContainerCreating 0 3s
try1-76cc5ffcc6-mm6tw 1/2 Running 0 3s
try1-76cc5ffcc6-r9q5n 1/2 Running 0 3s
try1-76cc5ffcc6-tx4dz 1/2 Running 0 3s
try1-9869bdb88-2wfnr 1/1 Terminating 0 12h
try1-9869bdb88-6bknl 1/1 Terminating 0 12h
try1-9869bdb88-786v8 1/1 Terminating 0 12h
try1-9869bdb88-gmvs4 1/1 Terminating 0 12h
try1-9869bdb88-lfvlx 1/1 Terminating 0 12h
try1-9869bdb88-rtchc 1/1 Terminating 0 12h

```

<br>

**12. readinessProbeのヘルスチェック・ファイルを作成します。各アクションに対して再びforループを使用することができます。このセットアップではラベルを活用するため、ポッド名を調べる必要がありません。ポッドには2つのコンテナがあるので、どちらのコンテナがコマンドを実行するかコンテナ名を記述してください。名前を指定しない場合は、最初のコンテナがデフォルトとなります。YAMLファイルをどのように編集したかによりますが、try1が最初のポッドで、goproxyが2番目のポッドとなるはずです。正しいコンテナが更新されるようにするには、kubectlコマンドに-c simpleappを追加します。ポッド名は異なるものになります。kubectl get podsコマンドの出力から、新しく起動したコンテナの名前を使用してください。文字がセカンダリプロンプトを表していることに注意してください、その文字を入力することはありません。**
```
student@cp:˜$ for name in $(kubectl get pod -l app=try1 -o name)
> do
> kubectl exec $name -c simpleapp -- touch /tmp/healthy
> done

```

<br>

**13. 次の1分ほどで、各ポッドのSidecarコンテナ（起動していなかったもの）がRunningにステータスを変更します。それぞれ2/2のコンテナが稼働していることがわかるはずです。**
```
student@cp:˜$ kubectl get pods

NAME READY STATUS RESTARTS AGE
nginx-6b58d9cdfd-g7lnk 1/1 Running 1 13h
registry-795c6c8b8f-7vwdn 1/1 Running 1 13h
try1-76cc5ffcc6-4rjvh 2/2 Running 0 3s
try1-76cc5ffcc6-bk5f5 2/2 Running 0 3s
try1-76cc5ffcc6-d8n5q 2/2 Running 0 3s
try1-76cc5ffcc6-mm6tw 2/2 Running 0 3s
try1-76cc5ffcc6-r9q5n 2/2 Running 0 3s
try1-76cc5ffcc6-tx4dz 2/2 Running 0 3s

```

<br>

**14. 特定のポッドのイベントを表示します。現在、両方のコンテナが動作しており、ポッドの状態は良好であるにもかかわらず、イベントセクションには問題が表示されているが、ステータスの変化やプローブの成功が表示されていないことに注意してください。**
```
student@cp:˜/app1$ kubectl describe pod try1-76cc5ffcc6-tx4dz | tail

Events:
Type Reason Age From Message
---- ------ ---- ---- -------
Normal Scheduled 7m46s default-scheduler Successfully assigned
default/try1-754bf9c75b-vx58x to cp
Normal Pulling 7m44s kubelet Pulling image
"10.97.177.111:5000/simpleapp"
Normal Pulled 7m44s kubelet Successfully pulled image
"10.97.177.111:5000/simpleapp" in 96.710062ms
Normal Created 7m43s kubelet Created container simpleapp
Normal Started 7m43s kubelet Started container simpleapp
Warning Unhealthy 7m6s (x9 over 7m42s) kubelet Readiness probe failed:
cat: /tmp/healthy: No such file or directory

```

<br>

**15. ポッド内の各コンテナのステータスを見ると、どちらもRunningでTrueを表示する準備が整っていることがわかるはずです。**
```
student@cp:˜/app1$ kubectl describe pod try1-76cc5ffcc6-tx4dz | grep -E 'State|Ready'

State: Running
Ready: True
State: Running
Ready: True
Ready True
ContainersReady True

```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter3/Lab3-4.md)


