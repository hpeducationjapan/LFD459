# 課題2.5: シンプルなDeploymentを作成する


Pod を作成しても、Kubernetes のオーケストレーション能力は活かせません。ここでは、Deployment を作成し、拡張性、信頼性、更新性を実現しています。

<br>

**1. ここで、コンテナ化されたウェブサーバー nginx を実行します。kubectl create を使用して、nginx ウェブサーバーを実行するシンプルな単一レプリカの Deployment を作成します。前回行ったように単一の Pod が作成されますが、他の機能と同様に実行を保証するための新しいコントローラーが追加されます。**
```
student@cp:˜$ kubectl create deployment firstpod --image=nginx

deployment.apps/firstpod created
```
<br>

**2. 新しい Deployment が存在し、希望する Pod 数が現在の数と一致することを確認します。カンマを使用すると、一度に 2 つのリソースタイプを要求できます。Tab キーは役に立ちます。単語が一意になるところまで入力したところで、Tab キーを押すと、単語が補完されます。Deployment では、希望する Pod 数と実行中の Pod 数が一致するように、各値に1 が表示される必要があります。Pod には再起動がゼロであることが表示されるはずです。**
```
student@cp:˜$ kubectl get deployment,pod

NAME                     READY UP-TO-DATE AVAILABLE AGE
deployment.apps/firstpod 1/1   1          1         2m42s

NAME                          READY STATUS  RESTARTS AGE
pod/firstpod-7d88d7b6cf-lrsbk 1/1   Running 0        2m42s
```

<br>

**3. Deployment の詳細を表示し、次に Pod を表示します。コマンドの出力を確認してください。健全な Deployment がどのようなものかを知っておくと、問題のトラブルシューティングの際に役に立ちます。自動生成された長いオブジェクト名を使用する場合は、再び Tab キーを使用すると便利です。Pod を表示するときに、firstpod\<Tab\> と入力すれば、その名前が完成します。**
```
student@cp:˜$ kubectl describe deployment firstpod

Name:              firstpod
Namespace:         default
CreationTimestamp: Tue, 21 Sep 2021 16:36:29 +0000
Labels:            app=firstpod
Annotations:       deployment.kubernetes.io/revision=1
Selector:          app=firstpod
Replicas:          1 desired | 1 updated | 1 total | 1 available....
StrategyType:      RollingUpdate
MinReadySeconds:   0
<output_omitted>
```
```
student@cp:˜$ kubectl describe pod firstpod<Tab>

Name:              firstpod-6bb4574d94-rqk76
Namespace:         default
Priority:          0
PriorityClassName: <none>
Node:              cp/10.128.0.2
Start Time:        Tue, 21 Sep 2021 16:36:29 +0000
Labels:            pod-template-hash=2660130850
                   app=firstpod
Annotations:       cni.projectcalico.org/podIP: 192.168.200.65/32
Status:            Running
IP:                192.168.200.65
Controlled By:     ReplicaSet/firstpod-6bb4574d94
<output_omitted>

```

<br>

**4. リソースはデフォルトのネームスペースにあることに注意してください。利用可能なネームスペースの一覧を取得します。**
```
student@cp:˜$ kubectl get namespaces

NAME            STATUS AGE
default         Active 20m
kube-node-lease Active 20m
kube-public     Active 20m
kube-system     Active 20m
```

<br>

**5. 初期状態の Namespace は 4 つあります。kube-system Namespace 内の Pod を見てください。**
```
student@cp:˜$ kubectl get pod -n kube-system

NAME                    READY STATUS  RESTARTS AGE
calico-node-5ftrr       2/2   Running 0        24m
calico-node-f7zrw       2/2   Running 0        21m
coredns-fb8b8dccf-cmkds 1/1   Running 0        24m
coredns-fb8b8dccf-grltk 1/1   Running 0        24m
etcd-v141-r24p          1/1   Running 0        23m
<output_omitted>
```

<br>

**6. 今度は、存在しない Namespace の Pod の参照を試みてください。エラーが表示されないことでしょう。**
```
student@cp:˜$ kubectl get pod -n fakenamespace

No resources found in fakenamespaces namespace.
```

<br>

**7. また、すべての Namespace のリソースを一度に表示することもできます。すべての Namespace のオブジェクトを一度に選択するには、--all-namespaces オプションを使用します。**
```
student@cp:˜$ kubectl get pod --all-namespaces

NAMESPACE   NAME                        READY STATUS  RESTARTS AGE
default     firstpod-69cfdfd8d9-kj6ql   1/1   Running 0        44m
kube-system calico-node-5ftrr           2/2   Running 0        92m
kube-system calico-node-f7zrw           2/2   Running 0        89m
kube-system coredns-fb8b8dccf-cmkds     1/1   Running 0        92m
<output_omitted>

```

<br>

**8. 複数のリソースを一度に見ることができます。なお、ほとんどのリソースは、ReplicaSet は rs、Pod は po、Service は svc、Endpoint は ep のような短い名前を持っています。Pod を削除した後も Endpoint は存在することに注意してください**
```
student@cp:˜$ kubectl get deploy,rs,po,svc,ep


NAME                     READY UP-TO-DATE AVAILABLE AGE
deployment.apps/firstpod 1/1   1          1         4m

NAME                                      DESIRED CURRENT READY....
replicaset.apps/firstpod-6bb4574d94-rqk76 1       1       1 ....

NAME                          READY STATUS  RESTARTS AGE
pod/firstpod-6bb4574d94-rqk76 1/1   Running 0        4m

NAME                 TYPE      CLUSTER-IP    EXTERNAL-IP PORT(S)     AGE
service/basicservice NodePort  10.108.147.76 <none>      80:31601/TCP 21m
service/kubernetes   ClusterIP 10.96.0.1     <none>      443/TCP     21m

NAME                   ENDPOINTS       AGE
endpoints/basicservice <none>          21m
endpoints/kubernetes   10.128.0.3:6443 21m

```

<br>

**9. ReplicaSet を削除し、リソースを再度表示します。ReplicaSet とそれが制御する Pod の年齢が 1 分未満になったことに注意してください。Deployment オペレーターは、既存のものを削除したときに新しいReplicaSet オペレーターを作成しています。新しいReplicaSet は、希望する仕様が現在のステータスと一致しない場合に、別の Pod を作成します。**
```
student@cp:˜$ kubectl delete rs firstpod-6bb4574d94-rqk76


replicaset.apps "firstpod-6bb4574d94-rqk76" deleted
```
```
student@cp:˜$ kubectl get deployment,rs,po,svc,ep

NAME                     READY UP-TO-DATE AVAILABLE AGE
deployment.apps/firstpod 1/1   1          1         7m

NAME                                      DESIRED CURRENT....
replicaset.apps/firstpod-6bb4574d94-rqk76 1       1 ....

NAME                         READY STATUS  RESTARTS AGE
pod/firstpod-7d99ffc75-p9hbw 1/1   Running 0        12s

NAME               TYPE      CLUSTER-IP EXTERNAL-IP PORT(S) AGE
service/kubernetes ClusterIP 10.96.0.1  <none>      443/TCP 24m

NAME                   ENDPOINTS       AGE
endpoints/kubernetes   10.128.0.2:6443 80m
endpoints/basicservice <none>          21m
```

<br>

**10. 今回はトップレベルコントローラーを削除します。約 30 秒後にすべてがシャットダウンされると、クラスター Service と作成したService の Endpoint だけが残っているのが見えるはずです。**
```
student@cp:˜$ kubectl delete deployment firstpod

deployment.apps "firstpod" deleted
```
```
student@cp:˜$ kubectl get deployment,rs,po,svc,ep

NAME                 TYPE      CLUSTER-IP    EXTERNAL-IP PORT(S)      AGE
service/basicservice NodePort  10.108.147.76 <none>      80:31601/TCP 35m
kubernetes           ClusterIP 10.96.0.1     <none>      443/TCP      24m

NAME                   ENDPOINTS       AGE
endpoints/basicservice <none>          21m
kubernetes             10.128.0.3:6443 24m

```

<br>

**11. しばらくは必要ないので、basicserviceのサービスも削除してください。**
```
student@cp:˜$ kubectl delete svc basicservice

service "basicservice" deleted

```
<br>

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Lab2-6.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)
