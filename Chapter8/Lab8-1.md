# 課題8.1: トラブルシューティング: アプリケーションのモニタリング

**概要**

マルチノード、非結合、一時的な環境では、トラブルシューティングが困難な場合があります。さらに、変化のスピードが速いとさらに難しくなります。特定のエラーとその修正に集中してその対処方法を記憶するのではなく、変化のペースが遅くなり、さまざまな分野がさらに成熟するまでは、トラブルシューティングの流れを学び、仮定を見直す方がより有効かもしれません。
<br>

**1. secondapp の Pod を表示すると、Running と表示されているはずです。これは、中のアプリケーションが正常に動作していることを意味するのではなく、Pod が動作していることを意味します。RESTARTS は、実行するために記述したコマンドによるものです。コマンド実行が完了したときにも Pod は存在し、コントローラーは Pod 内部に別のコンテナを再起動します。RESTARTS の数は、演習の実行時間によって異なります。**
```
student@cp/app2: ̃$ cd
```
```
student@cp: ̃$ kubectl get pods secondapp


NAME                        READY     STATUS      RESTARTS   AGE
secondapp                   2/2       Running     49         2d
```

**2. Pod をよく見てください。kubectl describe pod の出力結果の各行をチェックするように着実に作業します。問題がある場合、同じノードやボリュームで他の Pod が問題を起こしていないか？などを確認します。さらに各コンテナの状態を確認します。  
busy とwebserver の両方が Running と出力されるはずです。webserver の Restart Count は 0、busy の Restart Count は49 であることに注意してください。この場合、Pod は 49 時間稼働しているため、このような状態になることが予想されます。**
```
student@cp: ̃$ kubectl describe pod secondapp


Name:         secondapp
Namespace:    default
Node:         worker-wdrq/10.128.0.2
Start Time:   Fri, 13 Apr 2018 20:34:56 +0000
Labels:       example=second
Annotations:  <none>
Status:       Running
IP:           192.168.55.91
Containers:
  webserver:
<output_omitted>
    State:          Running
      Started:      Fri, 13 Apr 2018 20:34:58 +0000
    Ready:          True
    Restart Count:  0
<output_omitted>

busy:
<output_omitted>

    State:          Running
      Started:      Sun, 15 Apr 2018 21:36:20 +0000
    Last State:     Terminated
      Reason:       Completed
      Exit Code:    0
      Started:      Sun, 15 Apr 2018 20:36:18 +0000
      Finished:     Sun, 15 Apr 2018 21:36:18 +0000
    Ready:          True
    Restart Count:  49
    Environment:    <none>

```

**3. Pod の状態には 3 つの値があります。Pod は Initialized、Ready そして PodScheduled を報告することを確認します。**
```
<output_omitted>
Conditions:
  Type           Status
  Initialized    True
  Ready          True
  PodScheduled   True
<output_omitted
```

**4. エラーや警告が表示されるイベントがあるかどうかを確認し、問題の原因を特定します。**
```
Events:
Type    Reason   Age                From                  Message
----    ------   ----               ----                  -------
Normal  Pulling  34m (x50 over 2d)  kubelet, worker-wdrq  pullingimage "busybox"
Normal  Pulled   34m (x50 over 2d)  kubelet, worker-wdrq  Successfullypulled image "busybox"
Normal  Created  34m (x50 over 2d)  kubelet, worker-wdrq  Createdcontainer
Normal  Started  34m (x50 over 2d)  kubelet, worker-wdrq  Startedcontainer
```

**5. 各コンテナのログを確認します。ログ出力からエラーに関連する部分をふるいにかける必要があるかもしれません。コンテナによっては、busy に見られるように、全く出力がない場合もあります。**
```
student@cp: ̃$ kubectl logs secondapp webserver


192.168.55.0 - - [13/Apr/2018:21:18:13 +0000] "GET / HTTP/1.1" 200612 "-" "curl/7.47.0" "-"
192.168.55.0 - - [13/Apr/2018:21:20:35 +0000] "GET / HTTP/1.1" 200612 "-" "curl/7.53.1" "-"
127.0.0.1 - - [13/Apr/2018:21:25:29 +0000] "GET" 400 174 "-" "-" "-"
127.0.0.1 - - [13/Apr/2018:21:26:19 +0000] "GET index.html" 400 174"-" "-" "-"
<output_omitted>
```
```
student@cp: ̃$ kubectl logs secondapp busy


busystudent@cp: ̃$
```

**6. コンテナが DNS を使用し、外部と通信できることを確認します。secondapp の UID をまだ UID 2000 に制限していることを忘れないでください。これにより、一部のコマンドの実行が妨げられる可能性があります。また、アプリケーションが期待したタスクを完了できないなどのエラーも発生する可能性があります。**
```
student@cp: ̃$ kubectl exec  -it  secondapp -c busy -- sh
```

**[コンテナ内]**
```
/ $ nslookup www.linuxfoundation.org


/$ nslookup www.linuxfoundation.org
Server:10.96.0.10
Address:        10.96.0.10:53

Non-authoritative answer:
Name:        www.linuxfoundation.org
Address: 23.185.0.2

*** Can't find www.linuxfoundation.org: No answer
```
```
/$ cat /etc/resolv.conf


nameserver10.96.0.10
search default.svc.cluster.local svc.cluster.local
cluster.local c.endless-station-188822.internal
google.interna
loptions ndots:5
```

**7. nc (NetCat) を使って、リモートノードへのアクセスをテストします。nc にはいくつかのオプションがあり、問題がローカルノードにあるのか、ノード間にあるのか、ターゲットにあるのかをトラブルシュートするのに役立ちます。以下の例では接続が完了せず、control-c で中断しています。**
```
/ $ nc www.linux.com 25


25ˆCpunt!
```

**8. 問題を名前解決に絞り込むために、IP アドレスを使用してテストします。この場合、使用する IP は、Google の DNS サーバーでよく知られている IP です。次の例は、インターネットの名前解決は機能しているが、UID の問題で index.htmlファイルへのアクセスができないことを示しています。**
```
/ $ wget http://www.linux.com/


Connecting to www.linux.com (151.101.45.5:80)
Connecting to www.linux.com (151.101.45.5:443)
wget: can't open'index.html': Permission denied
```
```
/ $ exit
```

**[コンテナ内ここまで]**
<br>
<br>

**9. トラフィックが正しい Pod に送信されていることを確認します。Service と Endpoint の両方の詳細を確認してください。単純なタイプミスがあると、トラフィックが適切な Pod に到達しないことがあるので、使用中のポートに細心の注意を払いましょう。Labelや Selector にも誤字がないことを確認してください。**
```
student@cp: ̃$ kubectl get svc


NAME         TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP      10.96.0.1        <none>        443/TCP        10d
nginx        ClusterIP      10.108.95.67     <none>        443/TCP        10
dregistry     ClusterIP      10.105.119.236   <none>        5000/TCP       10d
secondapp    LoadBalancer   10.109.26.21     <pending>     80:32000/TCP   1d
thirdpage    NodePort       10.109.250.78    <none>        80:31230/TCP   1h
```
```
student@cp: ̃$ kubectl get svc secondapp -o yaml


<output_omitted>
  clusterIP: 10.109.26.21
  externalTrafficPolicy: Cluster
  ports:
  - nodePort: 32000
    port: 80
    protocol: TCP
    targetPort: 80
  selector:
    example: second
<output_omitted>

```

**10. Service の Endpoint が存在し、Namespace、ポート、プロトコルなどが期待される値があることを確認します。**
```
student@cp: ̃$ kubectl get ep


NAME         ENDPOINTS            AGE
kubernetes   10.128.0.3:6443      10d
nginx        192.168.55.68:443    10d
registry     192.168.55.69:5000   10d
secondapp    192.168.55.91:80     1d
thirdpage    192.168.241.57:80    1h
```
```
student@cp: ̃$ kubectl get ep secondapp -o yaml


apiVersion: v1
kind: Endpoints
metadata:
  creationTimestamp: 2018-04-14T05:37:32Z
<output_omitted>
```

**11. コンテナ、Service、Endpoint が動作している場合、問題は kube-proxy のようなインフラストラクチャサービスにある可能性があります。インフラストラクチャサービスが実行されていることを確認し、ログにエラーがないか確認してください。ノードが 2 つあるので、2 つのプロキシを確認することになります。kubeadm でクラスターを構築したため、プロキシはコンテナとして実行されます。他のシステムでは、journalctl を使用するか、/var/log/kube-proxy.logを参照する必要があるかもしれません。**
```
student@cp: ̃$ ps -elf |grep kube-proxy


<output_omitted
>4 S root      2652  2621  0  80   0 - 186908 -     15:23 ?        00:00:03
/usr/local/bin/kube-proxy 
--config=/var/lib/kube-proxy/config.conf --hostname-override=cp
0 S student  31656  9707  0  80   0 -  3715 pipe_w 19:02 pts/0    00:00:00 grep --color=auto
kube-proxy
```
```
student@cp: ̃$ journalctl -a | grep proxy


Apr 15 15:44:43 worker-nzjr audit[742]: AVC apparmor="STATUS"
 operation="profile_load" profile="unconfined" \
  name="/usr/lib/lxd/lxd-bridge-proxy" pid=742 comm="apparmor_parser"
Apr 15 15:44:43 worker-nzjr kernel: audit: type=1400
 audit(1523807083.011:11): apparmor="STATUS" \
  operation="profile_load" profile="unconfined" \
   name="/usr/lib/lxd/lxd-bridge-proxy" pid=742 comm="apparmor_parser"
Apr 15 15:45:17 worker-nzjr kubelet[1248]: I0415 15:45:17.153670
 1248 reconciler.go:217] operationExecutor.VerifyControllerAttachedVolume\
  started for volume "xtables-lock" \
   (UniqueName: "kubernetes.io/host-path/e701fc01-38f3-11e8-a142-\
   42010a800003-xtables-lock") \
   pod "kube-proxy-t8k4w" (UID: "e701fc01-38f3-11e8-a142-42010a800003")
```

**12. ププロキシログを 2 つとも見てください。I で始まる行は info、E は errors です。この例では、最後のメッセージに Endpoint のリストへの参照アクセスが RBAC によって拒否されたと書かれています。これは、Helm 経由のデフォルトインストールが RBACを認識していなかったためです。これはあくまで例であり、演習のノードでエラーが表示されることはないでしょう。コマンドライン補完を使用しない場合は、最初に可能な Pod 名を表示します。**
```
student@cp: ̃$ kubectl -n kube-system get pod
```
```
student@cp: ̃$ kubectl -n kube-system logs kube-proxy-fsdfr


I040517:28:37.091224       1 feature_gate.go:190] feature gates: map[]
W0405 17:28:37.100565       1 server_others.go:289] Flag proxy-mode=""
unknown, assuming iptables proxy
I0405 17:28:37.101846       1 server_others.go:138] Using iptables Proxier.
I0405 17:28:37.121601       1 server_others.go:171] Tearing downinactive rules.
<output_omitted>
E0415 15:45:17.086081       1 reflector.go:205] \
  k8s.io/kubernetes/pkg/client/informers/informers_generated/
  internalversion/factory.go:85: \
  Failed to list *core.Endpoints: endpoints is forbidden: \
    User "system:serviceaccount:kube-system:kube-proxy" cannot \
  list endpoints at the cluster scope:\
  [clusterrole.rbac.authorization.k8s.io "system:node-proxier" not found, \
    clusterrole.rbac.authorization.k8s.io "system:basic-user" not found,
  clusterrole.rbac.authorization.k8s.io \
  "system:discovery" not found]
```

**13. プロキシが問題の Service に対して期待されるルールを作成していることを確認します。Service に使用されている宛先ポート（この例では 32000）を確認します。**
```
student@cp: ̃$ sudo iptables-save |grep secondapp


-A KUBE-NODEPORTS -p tcp 
-m comment --comment "default/secondapp:" \
-m tcp --dport 32000 -j KUBE-MARK-MASQ
-A KUBE-NODEPORTS -p tcp 
-m comment --comment "default/secondapp:" \
-m tcp --dport 32000 -j KUBE-SVC-DAASHM5XQZF5XI3E
-A KUBE-SERVICES ! -s 192.168.0.0/16 -d 10.109.26.21/32 -p tcp \
-m comment --comment "default/secondapp: \
    cluster IP" -m tcp --dport 80 -j KUBE-MARK-MASQ
-A KUBE-SERVICES -d 10.109.26.21/32 -p tcp -m comment --comment \
"default/secondapp: cluster IP" -m tcp \
    --dport 80 -j KUBE-SVC-DAASHM5XQZF5XI3E
<output_omitted>
```

**14. iptables がターゲットにしているポートを確認することでプロキシが機能していることを確認します。もし失敗した場合は、2 つ目のターミナルを開き、リクエストを行ったときのプロキシログをそのまま表示します。**
```
student@cp: ̃$ curl localhost:32000


<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter8/Lab8-2.md)

