# 課題6.4: NetworkPolicyの実装

Kubernetes の初期アーキテクチャ設計として、すべての Pod が他のすべての Pod やノードに接続できるように設計された非分離型がありました。最近のリリースでは、NetworkPolicy を使用することで Pod を分離することができます。このポリシーは、Project Calico のようなネットワークプラグインがポリシーに従うことができる場合にのみ効果を発揮します。flannel のようなプラグインで使用した場合、ポリシーは何の効果もありません。matchLabels を使用すると、namespaceSelector を使用して選択できる Namespace 内をより細かく選択することができます。複数の Label を使用することで、複雑なルールを適用することができます。詳しくは、https://kubernetes.io/docs/concepts/services-networking/network-policies をご覧ください。

<br>

**1. すべてのトラフィックを拒否するデフォルトポリシーを作成することから始めます。クラスターに取り込まれると、他のポリシーで選択されていないすべての Pod に影響し、ほとんど閉じた環境を作り出します。ingress または egress のトラフィックのみを拒否したい場合は、他方のpolicyType を削除することができます。**
```
student@cp: ̃$ cd $HOME/app2/
```
```
student@cp: ̃/app2$ vim allclosed.yaml
```

![Chap6-9](/uploads/8f51ae3d5cc5fdc7341b56ccd3d28c80/Chap6-9.png)

[allclosed.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/allclosed.yaml)


**2. 新しい NetworkPolicy をテストする前に、このポリシーが適用されていない状態でネットワークアクセスが機能することを確認する必要があります。secondapp をアップデートして、nginx が動作する新しいコンテナを追加し、アクセスをテストしてください。まず、以下のように、nginx イメージと webserver という名前の 2 行を追加します。Pod が終了するまでに少し時間がかかるので、Pod を削除してからファイルを編集することにします。**
```
student@cp: ̃/app2$ kubectl delete pod secondapp

pod "secondapp" deleted
```
```
student@cp: ̃/app2$ vim second.yaml
```

![Chap6-10](/uploads/6a0101730d80f3e37f6e38243b43f5fb/Chap6-10.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/second-5.yaml)

**3. 新しい Pod を作成します。コンテナは 1 つしか起動せず、Pod は ContainerCreating から Error、CrashLoopBackOff に移行することに注意してください。次のステップでエラーのトラブルシューティングを行います。**
```
student@cp: ̃/app2$ kubectl create -f second.yaml

pod/secondapp created
```
```
student@cp: ̃/app2$ kubectl get pods

NAME                       READY  STATUS            RESTARTS   AGE
nginx-6b58d9cdfd-9fnl4     1/1    Running           1          2d
Registry-795c6c8b8f-hl5wf  1/1    Running           2          2d
secondapp                  1/2    CrashLoopBackOff  1          13s
<output_omitted>
```

**4. 障害に至るまでの出来事を詳しく見てみましょう。イメージはプルされ、コンテナは開始されました。しかし、コンテナの実行で失敗しました。**
```
student@cp: ̃/app2$ kubectl get event | grep secondapp

<output_omitted>
4m35s       Normal    Pulling             pod/secondapp                Pulling image "nginx"
5m24s       Normal    Pulled              pod/secondapp                Successfully pulled image "nginx" in 1.433s (1.433s including waiting). Image size: 72099501 bytes.
4m34s       Normal    Created             pod/secondapp                Created container webserver
4m34s       Normal    Started             pod/secondapp                Started container webserver
5m24s       Normal    Pulling             pod/secondapp                Pulling image "busybox"
5m23s       Normal    Pulled              pod/secondapp                Successfully pulled image "busybox" in 1.368s (1.368s including waiting). Image size: 2167089 bytes.
5m23s       Normal    Created             pod/secondapp                Created container busy
5m23s       Normal    Started             pod/secondapp                Started container busy
5m20s       Normal    Pulled              pod/secondapp                Successfully pulled image "nginx" in 1.421s (1.421s including waiting). Image size: 72099501 bytes.
25s         Warning   BackOff             pod/secondapp                Back-off restarting failed container webserver in pod secondapp_default(0cea7bc0-1089-495a-b355-9ba3878f1056)
```

**5. 前の出力で言及した webserver コンテナのログを表示します。user ディレクティブとディレクトリを作成する権限がないことに関するエラーがあることに注意してください。**
```
student@cp: ̃/app2$ kubectl logs secondapp webserver
```
![Chap6-11](/uploads/46a275a051404758a38095de43fbc307/Chap6-11.png)

**6. Pod を削除します。YAML ファイルを編集して、Pod 全体の UID の設定をコメントアウトします。**
```
student@cp: ̃/app2$ kubectl delete -f second.yaml

pod "secondapp" deleted
```
```
student@cp: ̃/app2$ vim second.yaml
```
![Chap6-12](/uploads/b5cb3ae969e87ee35afb0150ebe949fb/Chap6-12.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/second-6.yaml)


**7. 再度 Pod を作成します。今度は両方のコンテナが実行されるはずです。入力の速さによっては、前の Pod が完全に終了するのを待つ必要があるかもしれません。**
```
student@cp: ̃/app2$ kubectl create -f second.yaml

pod/secondapp created
```
```
student@cp: ̃/app2$ kubectl get pods

NAME                        READY     STATUS      RESTARTS   AGE
<output_omitted>
secondapp                   2/2       Running     0          5s
```

**8. NodePort Service を使って webserver を公開します。Label がないため、エラーとなるでしょう。**
```
student@cp: ̃/app2$ kubectl expose pod secondapp --type=NodePort --port=80

error:couldn't retrieve selectors via --selector flag orintrospection: the pod has no labels and cannot be exposedSee'kubectl expose -h'for help and examples.
```

**9. YAML ファイルを編集して metadata に Label を追加し、Pod 名の直後に example: second の Label を追加します。なお、delete コマンドに YAML ファイルを渡すことで、複数のリソースを一度に削除することができます。Pod を削除して再作成します。Pod がシャットダウンするのに 1 分ほどかかる場合があります。**
```
student@cp: ̃/app2$ kubectl delete -f second.yaml

pod "secondapp" deleted
```
```
student@cp: ̃/app2$ vim second.yaml
```
![Chap6-13](/uploads/a94fec129bd16e0e1a1351a44d899dd1/Chap6-13.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/second-7.yaml)

```
student@cp: ̃/app2$ kubectl create -f second.yaml

pod/secondapp created
```
```
student@cp: ̃/app2$ kubectl get pods

NAME                        READY     STATUS      RESTARTS   AGE
<output_omitted>
secondapp                   2/2       Running     0          15s
```

**10. 再びNodePort を公開する Service を別途作成します。この後、kubernetes の内部でリソースを結びつけるためにLabel が不可欠である事を確認していきます。**
```
student@cp: ̃/app2$ kubectl create service nodeport secondapp --tcp=80

service/secondapp created
```

**11. Service の詳細を見てみましょう。セレクタがapp: secondapp に設定されていることに注目してください。また、NodePort にも注目してください。以下の例では31655 ですが、実際は異なる場合があります。**
```
student@cp: ̃/app2$ kubectl get svc secondapp -o yaml

apiVersion: v1
kind: Service
metadata:
  creationTimestamp: "2020-04-16T04:40:07Z"
  labels:
    example: second
  managedFields:

....

spec:
  clusterIP: 10.97.96.75
  5externalTrafficPolicy: Cluster
  ports:
  - nodePort: 31665
    port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: secondapp
  sessionAffinity: None
  type: NodePort
status:
  loadBalancer: {}
```

**12. curl と前の出力に示されたClusterIP を使用して、Service へのアクセスをテストします。Label が他のリソースと一致しないので、curl コマンドは失敗するはずです。ハングアップした場合は、control-c でシェルに戻るように終了します。**
```
student@cp: ̃/app2$ curl http://10.97.96.75

curl: (7) Failed to connect to 10.97.96.75 port 80 after 0 ms: Couldn't connect to server

```

**13. Service を編集します。Label を secondapp と一致するように変更し、nodePort を新しいポートに設定します。このポートは、ファイアウォールを扱うチームによって特別に開放されている可能性があります。**
```
student@cp: ̃/app2$ kubectl edit svc secondapp
```

![Chap6-14](/uploads/d7a4509cf092936cc4888da773cf6f92/Chap6-14.png)

**14. 更新されたポート番号が正しく表示されていることを確認し、ClusterIP に注意してください。以下の例では、予想通り ClusterIPが10.97.96.75、ポートが32000 と表示されています。**
```
student@cp: ̃/app2$ kubectl get svc

NAME          TYPE      CLUSTER-IP     EXTERNAL-IP    PORT(S)        AGE
<output_omitted>
secondapp     NodePort  10.97.96.75    <none>         80:32000/TCP   5m
```

**15. ハイポートへのアクセスをテストします。ClusterIP:<low-port-number> のノードからテストしても、外部のhostIP:<high-port-number>からテストしても、デフォルトの nginx welcome ページが表示されるはずです。ハイポートはランダムに生成されるので、それが利用可能であることを確認してください。両方のノードが 32000 番ポートで Web サーバーを公開しているはずです。この例では、curl コマンドを使用していますが、ウェブブラウザを使用することもできます。**
```
student@cp: ̃/app2$ curl http://10.97.96.75

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```
```
student@cp: ̃/app2$ curl -4 ifconfig.io

35.184.219.5
```
```
[user@laptop  ̃]$ curl http://35.184.219.5:32000

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

**16. ここで、コンテナから外界への egress をテストします。netcat コマンドを使って、ポート 80 で動作している Web サーバーへのアクセスを確認することにします。まず、nginx へのローカルアクセスをテストし、次にリモートサーバーをテストします。**
```
student@cp:~/app2$ kubectl exec -it -c busy secondapp -- sh
```

**[コンテナ内]**
```
/$ nc -vz 127.0.0.1 80

127.0.0.1 (127.0.0.1:80) open
```
```
/$ nc -vz www.linux.com 80

www.linux.com (151.101.185.5:80) open
```
```
/$ exit
```

**[コンテナ内ここまで]**


<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Lab6-5.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

