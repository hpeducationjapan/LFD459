# 課題7.1: アプリケーションの公開: Service を公開する

**概要**  
この演習では、アプリケーションを他の Pod やクラスター外部に公開するさまざまな方法を探ります。以前の演習で使用したNodePort に、他の Service オプションを追加します。


**1. まず、デフォルトの Service タイプである ClusterIP を使用します。これはクラスター内部の IP であり、クラスター内部からしか到達できません。既存の Service を表示することから始めます。**
```
student@cp: ̃$ kubectl get svc

NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.96.0.1        <none>        443/TCP        8d
nginx        ClusterIP   10.108.95.67     <none>        443/TCP        8d
registry     ClusterIP   10.105.119.236   <none>        5000/TCP       8d
secondapp    NodePort    10.111.26.8      <none>        80:32000/TCP   7h
```

**2. secondapp の既存の Service を保存し、削除します。同じ Label、ポート、プロトコルが使用されていることを確認します。**
```
student@cp: ̃$ cd $HOME/app2
```
```
student@cp: ̃/app2$ kubectl get svc secondapp -o yaml > oldservice.yaml
```
```
student@cp: ̃/app2$ cat oldservice.yaml
```
```
student@cp: ̃/app2$ kubectl delete svc secondapp

service "secondapp" deleted
```

**3. 新しい YAML ファイルを使用して Service を再作成します。前の Pod と同じセレクタを使用します。作成後の新しい Service を調べ、TYPE とPORT(S) を確認します。**
```
student@cp: ̃/app2$ vim newservice.yaml
```

![Chap7-1](/uploads/9fad79b535ef97997a3885532697e20c/Chap7-1.png)

[newservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter7/Labfiles/newservice.yaml)

```
student@cp: ̃/app2$ kubectl create -f newservice.yaml

service/secondapp created
```
```
student@cp: ̃/app2$ kubectl get svc

NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)      AGE
kubernetes   ClusterIP   10.96.0.1        <none>        443/TCP      8d
nginx        ClusterIP   10.108.95.67     <none>        443/TCP      8d
registry     ClusterIP   10.105.119.236   <none>        5000/TCP     8d
secondapp    ClusterIP   10.98.148.52     <none>        80/TCP       14s
```

**4. アクセスできるかをテストします。デフォルトのウェルカムページが再び表示されることを確認してください。**
```
student@cp: ̃/app2$ curl http://10.98.148.52

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

**5. ここで、もう一つ簡単な Web サーバを作成します。今回はデフォルトのページとして nginx と異なる httpd のイメージを使用します。動作が確認できたら、Service のセレクタを編集して、新しいサーバを指すようにします。その後で Service のセレクタを元に戻します。これは、デプロイメント戦略として使うことができます。いくつかのコマンドは省略されていますが、このステップを完了することができるはずです。完了が難しい場合は、以前の内容を参照してください。**
```
student@cp: ̃/app2$ kubectl create deployment newserver --image=httpd
```

**6. newserver Label を確認します。**

**7. kubectl edit を使用して、newserver の Label をセレクタとして使用するように secondapp Service を変更します。**

**8. Service が新しいコンテンツを表示し、デフォルトの nginx ページが表示されないことをテストします**
```
student@cp: ̃/app2$ curl http://10.98.148.52

<html><body><h1>It works!</h1></body></html>
```

**9. セレクタを編集して nginx サーバに戻し、確認します。その後、newserver の Deployment を削除してください。**

**10. クラスターの外部にポートを公開するために、NodePort を作成します。これは前のステップでコマンドラインから実行しました。NodePort を作成すると、新しい ClusterIP が自動的に作成されます。YAML ファイルを再度編集し、type: NodePort を追加します。また、前章で述べたように、ファイアウォールのオープンポートに一致するように高い数のポートを追加します。既存の IPは不変なので、削除して再作成する必要があります。NodePort は、新しい ClusterIP を作成します。**
```
student@cp: ̃/app2$ vim newservice.yaml
```

![Chap7-2](/uploads/c957ad5629968c09a5b9ddb4cff2567f/Chap7-2.png)

[newservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter7/Labfiles/newservice-2.yaml)

```
student@cp: ̃/app2$ kubectl delete svc secondapp ; kubectl create  -f newservice.yaml

service "secondapp" deleted
service/secondapp created
```

**11. Service の新しい ClusterIP とポートを見つけます。**
```
student@cp: ̃/app2$ kubectl get svc

NAME         TYPE         CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP    10.96.0.1      <none>        443/TCP        8d
nginx        ClusterIP    10.108.95.67   <none>        443/TCP        8d
registry     ClusterIP    10.105.119.236 <none>        5000/TCP       8d
secondapp    NodePort     10.109.134.221 <none>        80:32000/TCP   4s
```
**12. secondapp Service 用の新しい ClusterIP を使用して、低いポート番号をテストします。**
```
student@cp: ̃/app2$ curl 10.109.134.221

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

**13. 外部ノードからホスト IP と高いコンテナポートへのアクセスをテストします。IP とポート番号は以下の例と異なることに注意してください。トラフィックは 192.168.0.0 ポート経由で到着するため、ネットワークポリシーが適用されていても動作するはずです。  
ローカルシステムに端末がない場合は、ブラウザを使用してください。**
```
student@cp: ̃/app2$ curl -4 ifconfig.io

35.184.219.5
```
```
user@laptop: ̃/Desktop$ curl http://35.184.219.5:32000

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

**14. LoadBalancer の使用は、ロードバランサーが利用可能であれば、外部のプロバイダーに非同期リクエストを行います。そしてNodePort を作成し、外部 IP を含む応答を待ちます。ローカルの NodePort はロードバランサが応答する前でも動作します。  
Service の YAML ファイルを編集して、type を LoadBalancer に変更します。**
```
student@cp: ̃/app2$ vim newservice.yaml
```

![Chap7-3](/uploads/59ed4c4b238f995d4f48865537b11bc9/Chap7-3.png)

[newservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter7/Labfiles/newservice-3.yaml)

```
student@cp: ̃/app2$ kubectl delete svc secondapp ; kubectl create -f newservice.yaml

service"secondapp" deleted
service/secondapp created
```

**15. クラウドプロバイダーがロードバランサーを提供するように設定されていないため、External-IP は保留（pending）状態のままです。VirtualBox で使用した場合、いくつかの問題が検出されています。**
```
student@cp: ̃/app2$ kubectl get svc

NAME         TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP      10.96.0.1        <none>        443/TCP        8d
nginx        ClusterIP      10.108.95.67     <none>        443/TCP        8d
registry     ClusterIP      10.105.119.236   <none>        5000/TCP       8d
secondapp    LoadBalancer   10.109.26.21     <pending>     80:32000/TCP   4s
```

**16. ローカルとリモートのノードから再度テストしてください。IP アドレスとポートは、環境によって下記の例とは異なるでしょう。**
```
serewic@laptop: ̃/Desktop$ curl http://35.184.219.5:32000

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

**17. また、CoreDNS が提供する、Service 作成時に動的に追加される DNS 名を利用することも可能です。まず、secondapp のbusyコンテナにログインしてください。**
```
student@cp: ̃/app2$ kubectl exec -it secondapp -c busy -- sh
```

**[コンテナ内]**


(a)	nslookup コマンドを使用して、secondapp Service を見つけます。次に、コンテナイメージを提供するために設定した registry Service を見つけます。期待した出力が得られない場合、もう一度試してみてください。3 つのリクエストのうち 1 つくらいはうまくいくはずです。

```
/ $ nslookup secondapp

Server:         10.96.0.10
Address:        10.96.0.10:53
Name:        secondapp.default.svc.cluster.local
Address: 10.96.214.133

*** Can't find secondapp.svc.cluster.local: No answer
*** Can't find secondapp.cluster.local: No answer
*** Can't find secondapp.c.endless-station-188822.internal: No answer
<output_omitted>
```
```
/ $ nslookup registry

Server:         10.96.0.10
Address:        10.96.0.10:53
Name:        registry.default.svc.cluster.local
Address: 10.110.95.21
<output_omitted>
```
(b)	コマンドで表示された DNS サーバーの IP に関連する FQDN を調べます。コマンドで表示される IP は下記の例と異なる場合があります。

```
/ $ nslookup 10.96.0.10

Server:         10.96.0.10
Address:        10.96.0.10:5310.0.96.10.in-addr.arpa        name = kube-dns.kube-system.svc.cluster.local
```

(c)	Service 名の解決を試みますが、レコードは戻ってこないはずです。その後、FQDN で試してみてください。同様にレコードは戻らずにエラーが出力されるはずです。default Namespace のみがチェックされていることに注意してください。FQDN はいつも答えが返ってくるわけではないので、何度か FQDN を確認する必要があるかもしれません。

```
/ $ nslookup kube-dns

Server:10.96.0.10
Address:        10.96.0.10:53

** server can't find kube-dns.default.svc.cluster.local: NXDOMAIN

*** Can't find kube-dns.svc.cluster.local: No answer
*** Can't find kube-dns.cluster.local: No answer
*** Can't find kube-dns.c.endless-station-188822.internal: No answer
```
```
/ $ nslookup kube-dns.kube-system.svc.cluster.local

Server:10.96.0.10
Address:        10.96.0.10:53
Name:        kube-dns.kube-system.svc.cluster.localAddress: 10.96.0.10

*** Can't find kube-dns.kube-system.svc.cluster.local: No answer
```

(d)	コンテナから出ます。

```
/ $ exit
```

**[コンテナ内ここまで]**

**18. multitenant という名前の新しい Namespace とmainapp という名前の新しい Deployment を作成します。Deployment のポート 80 を名前shopping を使用して公開します。**
```
student@cp: ̃/app2$ kubectl create ns multitenant

namespace/multitenant created
```
```
student@cp: ̃/app2$ kubectl -n multitenant create deployment mainapp --image=nginx

deployment.apps/mainappcreated
```
```
student@cp: ̃/app2$ kubectl -n multitenant expose deployment mainapp --name=shopping --type=NodePort --port=80

service/shopping exposed
```

**19. secondapp busy コンテナにログインし、mainapp へのアクセスをテストします。**
```
student@cp: ̃/app2$ kubectl  exec -it secondapp -c busy -- sh
```

**[コンテナ内]**

(a)	nslookup を使用して、新しい Service のアドレスを調べます。まず、Service 名だけで調べることから始めます。次に、Service 名に Namespace を追加します。busybox と他のアプリケーションが CoreDNS とどのように相互作用するかによって、いくつかの不都合な点があります。あなたの作業は動作するかもしれないし、いかないかもしれません。それぞれ何度か試してみてください。


```
/ $ nslookup shopping

Server:         10.96.0.10
Address:        10.96.0.10:53

** server can't find shopping.default.svc.cluster.local: NXDOMAIN

*** Can't find shopping.svc.cluster.local: No answer
<output_omitted>
```
```
/ $ nslookup shopping.multitenant

Server:         10.96.0.10
Address:        10.96.0.10:53
** server can't find shopping.multitenant: NXDOMAIN

*** Can't find shopping.multitenant: No answer
```
```
/ $ nslookup shopping.multitenant.svc.cluster.local

Server:         10.96.0.10
Address:        10.96.0.10:53

Name:        shopping.multitenant.svc.cluster.localAddress: 10.101.4.142

*** Can't find shopping.multitenant.svc.cluster.local: No answer
```

(b)	今度は、Service 名、そして Namespace を使った Service 名の順に使ってみて動作するかどうか試してみてください。Namespace を使った DNS は、デフォルトページへのアクセス権がなくても動作するはずです。RBAC を使用してアクセスを許可することができます。返された Service の ClusterIP を確認すると、新しく作成された Serviceと一致するはずです。


```
/ $ wget shopping

wget: bad address'shopping'
```
```
/ $ wget shopping.multitenant

Connecting to shopping.multitenant (10.101.4.142:80)
wget: can't open'index.html': Permission denied
```

(c)	このエラーがパーミッションに関するものであることがわかるように、もう一度試してみます。ローカルに書き込むのではなく、標準出力であるダッシュ（-）に書き込みます。確認が終了したらコンテナから抜けてください。

```
/ $ wget -O - shopping.multitenant

Connecting to shopping.multitenant (10.103.211.64:80)writing to stdout
<!DOCTYPE html>
<html><head>
<title>Welcome to nginx!</title>
<style>

....

</html>
-                    100% |**********************************************|   6120:00:00 ETA
written to stdout ̃

```
```
/ $ exit
```

<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter7/Lab7-2.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)





