# 課題3.3: プローブの設定

クライアントからのアクセスに先立ち、大きなデータセットをロードしたり、複雑なアプリケーションを起動する必要がある場合、readinessProbe を活用できます。チェックが満たされ成功した終了コードを返すまで、その Pod はクラスターから利用可能になりません。readinessProbes とlivenessProbes はどちらも同じ構文を使用し、名前以外は同じチェック機能を持っています。Pod が ready になる前、readinessProbe がチェックされ、その後引き続きlivenessProbe がチェックされます。  
livenessProbe は 3 種類あります。コマンドが成功を意味するゼロの終了値を返すかどうかチェックする機能。HTTP リクエストが 200 から 399 の範囲の応答コードを返すかどうかチェックする機能。最後の 3 つ目は TCP ソケットを使用するものです。次の例では、ファイル/tmp/healthyが作成され、アクセスできるようになったときにゼロの終了コードを返すコマンド cat を使用することにします。

<br>

**1. YAML 形式のデプロイメントファイルを編集し、readinessProbe のための数行を追加します。YAML を編集する際は、空白が重要であることに注意してください。インデントは、関連する行やファイル全体のどこに情報を関連付けるべきかを解析するために使用されます。インデントにはタブを使わず、スペースを使ってください。データの検証に関するエラーが発生した場合は、インデントを確認するとよいでしょう。また、ウェブサイトhttps://www.json2yaml.com/に YAML ファイルを貼り付けて、インデントがJSON 値にどのように影響するかを確認することも役立ちます。これは実際に Kubernetes が YAML ファイルを取り込む際に内部で行っていることです。今回編集に利用したファイルは tarball に含まれていますが、イメージ名をレジストリの IP アドレスに合うように編集する必要があります。**
```
student@cp:˜/app1$ vim simpleapp.yaml
```

![chap3-3](/uploads/0ea04a8eb2d5c64b3d4cc17face2576b/chap3-3.png)

[simpleapp.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter3/Labfiles/simpleapp.yaml)

<br>

**2. try1のデプロイメントを削除し、再作成します。**
```
student@cp:˜/app1$ kubectl delete deployment try1

deployment.apps "try1" deleted


student@cp:˜/app1$ kubectl create -f simpleapp.yaml

deployment.apps/try1 created

```

<br>

**3. 新しい Deployment try1 では、6 つの Pod が作られるはずですが、利用可能な Pod はゼロと表示されます。これは/tmp/healthyファイルが欠落しているからです。**
```
student@cp:˜/app1$ kubectl get deployment

NAME     READY UP-TO-DATE AVAILABLE AGE
nginx    1/1   1          1         19m
registry 1/1   1          1         19m
try1     0/6   6          0         15s

```

<br>

**4. それらの Pod を詳しく見てみましょう。kubectl describe pod と kubectl logs を使用して問題を調査します（ログがない場合もあります）。ヘルスチェックファイルを作成するテストを行うため、try1 Pod のうちの 1 つを選択します。**
```
student@cp:˜/app1$ kubectl get pods

NAME                      READY STATUS  RESTARTS AGE
nginx-6b58d9cdfd-g7lnk    1/1   Running 1        40m
registry-795c6c8b8f-7vwdn 1/1   Running 1        40m
try1-9869bdb88-2wfnr      0/1   Running 0        26s
try1-9869bdb88-6bknl      0/1   Running 0        26s
try1-9869bdb88-786v8      0/1   Running 0        26s
try1-9869bdb88-gmvs4      0/1   Running 0        26s
try1-9869bdb88-lfvlx      0/1   Running 0        26s
try1-9869bdb88-rtchc      0/1   Running 0        26s


```

<br>

**5.対話的に bash シェルを実行し、空の/tmp/healthy ファイルを作ります。**
```
student@cp:˜/app1$ kubectl exec -it try1-9869bdb88-rtchc -- /bin/bash
```
```
※コンテナ内

root@try1-9869bdb88-rtchc:/# touch /tmp/healthy

root@try1-9869bdb88-rtchc:/# exit

exit

```

<br>

**6. 少なくとも 5 秒待って、もう一度 Pod を確認します。プローブが再び実行されると、コンテナはすぐに利用可能と表示されるはずです。/tmp/healthy ファイルを持つ Pod は Running 状態となり、READY 状態の1/1 が表示されるはずです。残りは0/1 を
表示し続けるでしょう。**
```
student@cp:˜/app1$ kubectl get pods

NAME                      READY STATUS  RESTARTS AGE
nginx-6b58d9cdfd-g7lnk    1/1   Running 1        44m
registry-795c6c8b8f-7vwdn 1/1   Running 1        44m
try1-9869bdb88-2wfnr      0/1   Running 0        4m
try1-9869bdb88-6bknl      0/1   Running 0        4m
try1-9869bdb88-786v8      0/1   Running 0        4m
try1-9869bdb88-gmvs4      0/1   Running 0        4m
try1-9869bdb88-lfvlx      0/1   Running 0        4m
try1-9869bdb88-rtchc      1/1   Running 0        4m

```

<br>

**7. 残りの Pod でも同様に空の/tmp/healthy ファイルを作ります。各 Pod を更新する簡単な方法として、for ループが使用できます。なお、コマンド出力に表示されている > はセカンダリプロンプトを表しており、その文字を入力することはありません。**
```
student@cp:˜$ for name in try1-9869bdb88-2wfnr try1-9869bdb88-6bknl \
> try1-9869bdb88-786v8 try1-9869bdb88-gmvs4 try1-9869bdb88-lfvlx
> do
> kubectl exec $name -- touch /tmp/healthy
> done

```

<br>

**8. プローブが/tmp/healthy ファイルをチェックし、ヘルスチェックが成功するまでには、しばらく時間がかかる場合があります。**
```
student@cp:˜/app1$ kubectl get pods

NAME                      READY STATUS  RESTARTS AGE
nginx-6b58d9cdfd-g7lnk    1/1   Running 1        1h
registry-795c6c8b8f-7vwdn 1/1   Running 1        1h
try1-9869bdb88-2wfnr      1/1   Running 0        22m
try1-9869bdb88-6bknl      1/1   Running 0        22m
try1-9869bdb88-786v8      1/1   Running 0        22m
try1-9869bdb88-gmvs4      1/1   Running 0        22m
try1-9869bdb88-lfvlx      1/1   Running 0        22m
try1-9869bdb88-rtchc      1/1   Running 0        22m

```

<br>

**9. Pod が健全であることがわかったので、livenessProbe を使用して Pod が健全であることを追跡したいと思うかもしれません。1 つのプローブreadinessProbe で Pod が利用可能になったときを判断し、2 つ目のプローブとしてlivenessProbe を使うことで継続的な健全性を確認できます。  
Deployment を再度編集します。以下のように、livenessProbe セクションを追加します。今回は、ポート 8080 に応答するシンプルな アプリケーションを実行する Sidecar コンテナを Pod に追加します。名前の前にダッシュ（-）があることに注意してください。また、goproxy は、先ほどの simpleapp のimage: 行の前にある-と同じ数のスペースでインデントされています。  
この例では、7 つのスペースになります。**
```
student@cp:˜/app1$ vim simpleapp.yaml

```
![chap3-4](/uploads/c554e0394e598b8323c7b077d9184479/chap3-4.png)

[simpleapp.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter3/Labfiles/simpleapp-2.yaml)

<br>

**10. Deployment を削除して再作成します。**
```
student@cp:˜$ kubectl delete deployment try1

deployment.apps "try1" deleted
```
```
student@cp:˜$ kubectl create -f simpleapp.yaml

deployment.apps/try1 created

```

<br>

**11. 新しく作成された Pod を表示します。1 つの Pod に 2 つのコンテナがあり、1 つのコンテナだけが実行されていることに気づくでしょう。新しい simpleapp コンテナは/tmp/healthyファイルを持たないので、再び/tmp/healthyファイルが作られるまで利用できません。コンテナの引数に、ファイルを作成するコマンドを含めることができます。以下の出力では、古い Pod が終了するのに少し時間がかかることを示しています。**
```
student@cp:˜$ kubectl get pods

NAME                      READY STATUS            RESTARTS AGE
nginx-6b58d9cdfd-g7lnk    1/1   Running           1        13h
registry-795c6c8b8f-7vwdn 1/1   Running           1        13h
try1-76cc5ffcc6-4rjvh     1/2   Running           0        3s
try1-76cc5ffcc6-bk5f5     1/2   Running           0        3s
try1-76cc5ffcc6-d8n5q     0/2   ContainerCreating 0        3s
try1-76cc5ffcc6-mm6tw     1/2   Running           0        3s
try1-76cc5ffcc6-r9q5n     1/2   Running           0        3s
try1-76cc5ffcc6-tx4dz     1/2   Running           0        3s
try1-9869bdb88-2wfnr      1/1   Terminating       0        12h
try1-9869bdb88-6bknl      1/1   Terminating       0        12h
try1-9869bdb88-786v8      1/1   Terminating       0        12h
try1-9869bdb88-gmvs4      1/1   Terminating       0        12h
try1-9869bdb88-lfvlx      1/1   Terminating       0        12h
try1-9869bdb88-rtchc      1/1   Terminating       0        12h

```

<br>

**12. readinessProbe のヘルスチェックファイルを作成します。各アクションに対して再度 for ループを使用できます。このセットアップでは Label を活用するため、Pod 名を調べる必要がありません。今回の Pod には 2 つのコンテナがあるので、どちらのコンテナでコマンドを実行するかコンテナ名を指定する必要があります。コンテナ名を指定しない場合、最初のコンテナがデフォルトとなります。YAML ファイルをどのように編集したかによりますが、simpleapp が最初の Pod で、goproxy が 2 番目の Pod になるはずです。正しいコンテナが更新されるようにするには、kubectl コマンドに -c simpleapp を追加します。みなさんの環境の Pod 名は以下とは異なるものになります。kubectl get pods コマンドの出力から、新しく起動したコンテナの名前を使用します。次の実行例において > 文字がセカンダリプロンプトを表していることに注意してください。その文字を入力することはありません。**
```
student@cp:˜$ for name in $(kubectl get pod -l app=try1 -o name)
> do
> kubectl exec $name -c simpleapp -- touch /tmp/healthy
> done

```

<br>

**13. その後 1 分ほどで、各 Pod の Sidecar コンテナ（Running ではなかったもの）のステータスがRunning に変更されます。それぞれ2/2 のコンテナが稼働していることがわかるはずです。**
```
student@cp:˜$ kubectl get pods

NAME                      READY STATUS  RESTARTS AGE
nginx-6b58d9cdfd-g7lnk    1/1   Running 1        13h
registry-795c6c8b8f-7vwdn 1/1   Running 1        13h
try1-76cc5ffcc6-4rjvh     2/2   Running 0        3s
try1-76cc5ffcc6-bk5f5     2/2   Running 0        3s
try1-76cc5ffcc6-d8n5q     2/2   Running 0        3s
try1-76cc5ffcc6-mm6tw     2/2   Running 0        3s
try1-76cc5ffcc6-r9q5n     2/2   Running 0        3s
try1-76cc5ffcc6-tx4dz     2/2   Running 0        3s

```

<br>

**14. 特定の Pod の Event を表示します。現在、両方のコンテナが動作しており Pod の状態は良好であるにもかかわらず、Event セクションには問題のみが表示され、ステータスの変化やプローブの成功が表示されていないことに注意してください。**
```
student@cp:˜/app1$ kubectl describe pod try1-76cc5ffcc6-tx4dz | tail

Events:
  Type     Reason     Age                  From               Message
  ----     ------     ----                 ----               -------
  Normal   Scheduled  7m46s                default-scheduler  Successfully assigned default/try1-754bf9c75b-vx58x to cp
  Normal   Pulling    7m44s                kubelet            Pulling image "10.97.177.111:5000/simpleapp"
  Normal   Pulled     7m44s                kubelet            Successfully pulled image "10.97.177.111:5000/simpleapp" in 96.710062ms
  Normal   Created    7m43s                kubelet            Created container simpleapp
  Normal   Started    7m43s                kubelet            Started container simpleapp
  Warning  Unhealthy  7m6s (x9 over 7m42s) kubelet            Readiness probe failed: cat: /tmp/healthy: No such file or directory

```

<br>

**15. Pod 内の各コンテナのステータスを見ると、どちらもRunning で Ready 項目はTrue であることがわかるはずです。**
```
student@cp:˜/app1$ kubectl describe pod try1-76cc5ffcc6-tx4dz | grep -E 'State|Ready'

  State:         Running
  Ready:         True
  State:         Running
  Ready:         True
Ready            True
ContainersReady  True

```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter3/Lab3-4.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)


