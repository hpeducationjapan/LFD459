# 課題7.1: アプリケーションを公開する。サービスを公開する

**概要**  
このラボでは、アプリケーションを他のポッドやクラスタ外部に公開するさまざまな方法を探ります。以前のラボで使用した NodePort に、他のサービス・オプションを追加します。

**1. まず、デフォルトのサービスタイプClusterIPを使用します。これはクラスタ内部IPで、クラスタ内部からしか到達できません。既存のサービスを表示することから始めます。**
```
student@cp: ̃$ kubectl get svc


NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.96.0.1        <none>        443/TCP        8d
nginx        ClusterIP   10.108.95.67     <none>        443/TCP        8d
registry     ClusterIP   10.105.119.236   <none>        5000/TCP       8d
secondapp    NodePort    10.111.26.8      <none>        80:32000/TCP   7h
```

**2. secondappの既存のサービスを保存し、削除します。同じラベル、ポート、プロトコルが使用されていることを確認します。**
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

**3. 新しいYAMLファイルを使用してサービスを再作成します。前のポッドと同じセレクタを使用します。作成後の新しいサービスを調べ、TYPEとPORT(S)を確認します。**
```
student@cp: ̃/app2$ vim newservice.yaml
```

![Chap7-1](/uploads/9fad79b535ef97997a3885532697e20c/Chap7-1.png)

[newservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter7/Labfiles/newservice.yaml)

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

**4. アクセスをテストします。デフォルトのウェルカムページが再び表示されるはずです。**
```
student@cp: ̃/app2$ curl http://10.98.148.52


<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

**5. ここで、もう一つ簡単なWebサーバを作成します。今回はデフォルトのページがnginxと異なるため、httpdのイメージを使用します。動作が確認できたら、サービスセレクタを編集して、新しいサーバを指すようにし、その後、元に戻します。これは、デプロイメント戦略として使うことができます。コマンドは省略されています。このステップを完了することができるはずです。それ以外の場合は、以前の内容を参照してください。**
```
student@cp: ̃/app2$ kubectl create deployment newserver --image=httpd
```

**6. ニューサーバーラベルの位置を確認します。**

**7. kubectl editを使用して、newserverのラベルをセレクタとして使用するようにサービスを変更します。**

**8. サービスが新しいコンテンツを表示し、デフォルトのnginxページが表示されないことをテストします。**
```
student@cp: ̃/app2$ curl http://10.98.148.52


<html><body><h1>It works!</h1></body></html>
```

**9. セレクタを編集してnginxサーバに戻し、テストします。その後、newserverのデプロイメントを削除してください。**

**10. クラスタの外部にポートを公開するために、NodePortを作成します。これは前のステップでコマンドラインから実行しました。NodePortを作成すると、新しいClusterIPが自動的に作成されます。YAMLファイルを再度編集します。タイプを追加します。NodePortを追加します。また、前章で述べたように、ファイアウォールのオープンポートに一致するようにhighportを追加します。既存のIPは不変なので、削除して再作成する必要があります。NodePortは、新しいClusterIPを作成します。**
```
student@cp: ̃/app2$ vim newservice.yaml
```

![Chap7-2](/uploads/c957ad5629968c09a5b9ddb4cff2567f/Chap7-2.png)

[newservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter7/Labfiles/newservice-2.yaml)

```
student@cp: ̃/app2$ kubectl delete svc secondapp ; kubectl create  -f newservice.yaml


service "secondapp" deleted
service/secondapp created
```

**11. サービスの新しいClusterIPとポートを検索します。**
```
student@cp: ̃/app2$ kubectl get svc


NAME         TYPE         CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP    10.96.0.1      <none>        443/TCP        8d
nginx        ClusterIP    10.108.95.67   <none>        443/TCP        8d
registry     ClusterIP    10.105.119.236 <none>        5000/TCP       8d
secondapp    NodePort     10.109.134.221 <none>        80:32000/TCP   4s
```
**12. secondappサービス用の新しいClusterIPを使用して、低いポート番号をテストします。**
```
student@cp: ̃/app2$ curl 10.109.134.221


<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

**13. 外部ノードからホストIPとハイコンテナ・ポートへのアクセスをテストします。あなたのIPとポートは異なるでしょう。トラフィックは192.168.0.0ポート経由で到着するため、ネットワークポリシーが適用されていても、動作するはずです。ローカルシステムに端末がない場合は、ブラウザを使用してください。**
```
student@cp: ̃/app2$ curl ifconfig.io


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

**14. ロードバランサーの使用は、ロードバランサーが利用可能であれば、外部のプロバイダーに非同期リクエストを行います。そして、NodePortを作成し、外部IPを含む応答を待ちます。ローカルNodePortはロードバランサが返信する前でも動作します。YAMLファイルを編集して、タイプをLoadBalancerに変更します。**
```
student@cp: ̃/app2$ vim newservice.yaml
```

![Chap7-3](/uploads/59ed4c4b238f995d4f48865537b11bc9/Chap7-3.png)

[newservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter7/Labfiles/newservice-3.yaml)

```
student@cp: ̃/app2$ kubectl delete svc secondapp ; kubectl create -f newservice.yaml


service"secondapp" deleted
service/secondapp created
```

**15. クラウドプロバイダーがロードバランサーを提供するように構成されていないため、External-IPは保留状態のままです。VirtualBoxで使用した場合、いくつかの問題が発見されています。**
```
student@cp: ̃/app2$ kubectl get svc


NAME         TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP      10.96.0.1        <none>        443/TCP        8d
nginx        ClusterIP      10.108.95.67     <none>        443/TCP        8d
registry     ClusterIP      10.105.119.236   <none>        5000/TCP       8d
secondapp    LoadBalancer   10.109.26.21     <pending>     80:32000/TCP   4s
```

**16. ローカルとリモートのノードから再度テストしてください。IPアドレスとポートは、あなたのノードで異なるでしょう。**
```
serewic@laptop: ̃/Desktop$ curl http://35.184.219.5:32000


<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

**17. また、CoreDNSが提供する、サービス作成時に動的に追加されるDNS名を利用することも可能です。まず、secondappのbusyコンテナにログインしてください。**
```
student@cp: ̃/app2$ kubectl exec -it secondapp -c busy -- sh
```

**[コンテナ内]**


(a)	nslookupコマンドを使用して、secondappサービスを見つけます。次に、コンテナイメージを提供するために構成したレジストリサービスを見つけます。期待通りの出力が得られない場合は、もう一度試してみてください。3つのリクエストのうち1つくらいはうまくいきます。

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
(b)	コマンドで表示されたDNSサーバーのIPに関連するFQDNを調べます。お客様のIPは異なる場合があります。

```
/ $ nslookup 10.96.0.10


Server:         10.96.0.10
Address:        10.96.0.10:5310.0.96.10.in-addr.arpa        name = kube-dns.kube-system.svc.cluster.local
```

(c)	サービス名の解決を試みますが、レコードは戻ってこないはずです。その後、FQDNで試してみてください。エラーに目を通してください。デフォルトの名前空間のみがチェックされていることに注意してください。FQDNはいつも答えが返ってくるわけではないので、何度か確認する必要があるかもしれません。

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
/$ nslookup kube-dns.kube-system.svc.cluster.local


Server:10.96.0.10
Address:        10.96.0.10:53
Name:        kube-dns.kube-system.svc.cluster.localAddress: 10.96.0.10

*** Can't find kube-dns.kube-system.svc.cluster.local: No answer
```

(d)	コンテナから外に出る

```
/ $ exit
```

**[コンテナ内ここまで]**

**18. multitenant という名前の新しいネームスペースと mainapp という名前の新しいデプロイメントを作成します。デプロイメントのポート 80 を名前 shopping を使用して公開します。**
```
student@cp: ̃/app2$ kubectl create ns multitenant


namespace/multitenant created
```
```
student@cp: ̃/app2$ kubectl -n multitenant create deployment mainapp --image=nginx


deployment.apps/mainappcreated
```
```
student@cp: ̃/app2$kubectl -n multitenant expose deployment mainapp --name=shopping \--type=NodePort --port=80


service/shopping exposed
```

**19. secondapp busy containerにログインし、mainappへのアクセスをテストします。**
```
student@cp: ̃/app2$ kubectl  exec -it secondapp -c busy -- sh
```

**[コンテナ内]**

(a)	nslookupを使用して、新しいサービスのアドレスを決定します。まず、サービス名だけを使用することから始めます。その後、サービス名と名前空間を追加します。busyboxと他のアプリケーションがCoreDNSとどのように相互作用するかについて、いくつかの不都合な点があります。あなたの対応はうまくいくかもしれないし、いかないかもしれません。それぞれ何度か試してみてください。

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

(b)	今度は、サービス名、そして名前空間を使った名前の順に使ってみて、うまくいくかどうか試してみてください。名前空間を使ったDNSは、デフォルトページへのアクセス権がなくても、動作するはずです。RBACを使用してアクセスを許可することができます。返されたサービスClusterIPを確認すると、新しく作成されたサービスと一致するはずです。

```
/ $ wget shopping


wget: bad address'shopping'
```
```
/ $ wget shopping.multitenant


Connecting to shopping.multitenant (10.101.4.142:80)wget: can't open'index.html': Permission denied
```

(c)	このエラーはパーミッションに関するものであることがわかるので、もう一度試してみますが、ローカルに書き込むのではなく、標準出力であるダッシュ（-）に書き込みます。

```
 ̃$ wget -O - shopping.multitenantV2023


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

<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter7/Lab7-2.md)





