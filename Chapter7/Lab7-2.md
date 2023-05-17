# 課題7.2: サービスメッシュとイングレスコントローラー

クラスタの外部に公開するサービスが大量にある場合や、ホストノードの少ない番号のポートを公開する場合は、イングレスコントローラをデプロイすることができます。Kubernetes.ioではnginxとGCEのコントローラがよく紹介されていますが、多くの中から選ぶことができます。Istio、Linkerd、Contour、Aspenなどのサービスメッシュを利用すれば、さらに多くの機能性とメトリクスが得られます。

**1. 独自のスクリプトを使って、linkerdをインストールします。かなり多くの出力があります。そのすべてを表示する代わりに、出力は省略されています。出力に目を通し、すべてに緑のチェックマークがつくことを確認してください。いくつかのステップは完了するのに数分かかるかもしれません。インストールを簡単にするために、各コマンドをここに列挙します。また、これらの手順は setupLinkerd.txt ファイルに記載されています。**

Linkerdの最新バージョンは、いくつかの問題がある可能性があります。そのため、私たちは2.12.2や2.11.4のようなLinkerdの安定したバージョンを使用することにしています。時間と興味が許す限り、他のバージョンも自由に試してみてください。必要に応じて、linkerd uninstallとlinkerd uninjectを調査してください。
コマンドによっては、様々なポッドをスピンアップするのに時間がかかるものがあります。


```
student@cp: ̃/app2$curl -sL run.linkerd.io/install > setup.sh
```
```
student@cp: ̃/app2$ vim setup.sh
```

![Chap7-4](/uploads/8c8bea5e581ada06c6e4d136f4cc2ec3/Chap7-4.png)

```
student@cp: ̃/app2$ sh setup.sh
```
```
student@cp: ̃/app2$ export PATH=$PATH:/home/student/.linkerd2/bin
```
```
student@cp: ̃/app2$ linkerd check --pre
```
```
student@cp: ̃/app2$ linkerd install --crds | kubectl apply -f -
```
```
student@cp: ̃/app2$ linkerd install | kubectl apply -f -
```
```
student@cp: ̃/app2$ linkerd check
```
```
student@cp: ̃/app2$ linkerd viz install | kubectl apply -f -
```
```
student@cp: ̃/app2$ linkerd viz check
```
```
student@cp: ̃/app2$ linkerd viz dashboard &
```

**2. デフォルトでは、GUI は localhost 上で利用可能で、最後の dashboard コマンドで設定します。ノードにクラウドプロバイダーを使用している場合、外部からのアクセスを許可するためにサービスとデプロイメントを編集する必要があります。61行目にある-enforced-hostの等号以降の文字をすべて削除するように編集してください。**
```
student@cp: ̃/app2$ kubectl -n linkerd-viz edit deploy web
```

![Chap7-5](/uploads/13a80af57c0555c82651ee61cda04a45/Chap7-5.png)

**3. ここで、httpのnodePortとtypeをNodePortになるように編集します。**
```
student@cp: ̃/app2$ kubectl edit svc web -n linkerd-viz
```

![Chap7-6](/uploads/04b9d539841f7e6a783be672c4776100/Chap7-6.png)

**4. ローカルブラウザーでパブリックIPにアクセスするテストを行ってください。あなたのIPは、以下に示すものとは異なるでしょう。**
```
student@cp: ̃/app2$ curl ifconfig.io


104.197.159.20
```

**5. ローカルシステムからブラウザを開き、パブリックIPと31500のような大きな数字のnodePortにアクセスします。これは、出力に表示されるlocalhostのポートではありません。**


![Chap7-7](/uploads/b0b53440fd5382287e39e668ffc4eccf/Chap7-7.png)

**6. linkerdがオブジェクトに注目するためには、アノテーションを追加する必要があります。linkerd injectコマンドはこれをやってくれます。YAMLを生成し、それをlinkerdにパイプし、再びkubectlにパイプします。オブジェクトの作成方法についてエラーが出るかもしれませんが、処理はうまくいきます。バックスラッシュを省略すれば、コマンドは1行で実行できます。**
```
student@cp: ̃/app2$  kubectl -n multitenant get deploy mainapp -o yaml | \linkerd inject - | kubectl apply -f -


<output_omitted>
```

**7. GUIを確認すると、マルチテナントのネームスペースとポッドがメッシュ化され、名前がリンクになっていることが確認できるはずです。**

**8. ポッドにトラフィックを発生させ、GUIでトラフィックを観察する。**
```
student@cp: ̃$ kubectl -n multitenant get svc


NAME       TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
shopping   NodePort   10.102.8.205   <none>        80:32518/TCP   4h54m
```
```
student@cp: ̃$ curl 10.102.8.205


<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

![Chap7-8](/uploads/5f3af7cfadfb3ef760169ec98c9a5ec6/Chap7-8.png)


**9. mainappのデプロイメントをスケールアップします。トラフィックを発生させ、すべてのポッドのメトリクスを取得する。**
```
student@cp: ̃$ kubectl -n multitenant scale deploy mainapp --replicas=5


deployment.apps/mainapp scaled
```
```
student@cp: ̃$ curl 10.102.8.205   #Several times
```

**10. GUIで提供されるその他の情報の一部を紹介します。**

![Chap7-9](/uploads/ce29ed3519eb7614bc042dedfde995d9/Chap7-9.png)

**11. Linkerdにはイングレスコントローラーが付属していませんので、トラフィックを管理するために追加します。Helmを活用します。
ングコントローラーをインストールするためのチャートです。ハブを検索すると、多くの利用が可能であることがわかります。**
```
student@cp: ̃$ helm search hub ingress


URL                                                       CHART VERSIONAPP VERSION               DESCRIPTION
https://artifacthub.io/packages/helm/k8s-as-hel...        1.0.2v1.0.0                    Helm Chart representing a single Ingress Kubern...
https://artifacthub.io/packages/helm/openstack-...        0.2.1v0.32.0                   OpenStack-Helm Ingress Controller
<output_omitted>
https://artifacthub.io/packages/helm/api/ingres...        3.29.10.45.0                    Ingress controller for Kubernetes using NGINX a...
https://artifacthub.io/packages/helm/wener/ingr...        3.31.00.46.0                    Ingress controller for Kubernetes using NGINX a...
https://artifacthub.io/packages/helm/nginx/ngin...        0.9.2
1.11.2NGINX Ingress Controller<output_omitted>
```

**12. NGINXが提供する人気のイングレスコントローラーを使用します。**
```
student@cp: ̃$ helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx


"ingress-nginx" has been added to your repositories
```
```
student@cp: ̃$ helm repo update


Hang tight while we grab the latest from your chart repositories......
Successfully got an update from the "ingress-nginx" chart 
repositoryUpdate Complete. -Happy Helming!-
```

**13. values.yamlファイルをダウンロードして編集し、Deploymentの代わりにDaemonSetを使用するように変更します。こうすることで、外部のロードバランサーを使用する場合にトラフィックを処理するためのポッドが各ノード上に存在することになります。**
```
student@cp: ̃$ helm fetch ingress-nginx/ingress-nginx --untar
```
```
student@cp: ̃$ cd ingress-nginx
```
```
student@cp: ̃/ingress-nginx$ ls


CHANGELOG.mdChart.yaml  OWNERS  README.md  ci  templates  values.yaml
```
```
student@cp: ̃/ingress-nginx$vim values.yaml
```

![Chap7-10](/uploads/cb80b503e8f57183a108890995e95eb8/Chap7-10.png)

[values.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter7/Labfiles/values.yaml)

**14. 次に、チャートを使ってコントローラをインストールします。ドット(.)を使ってカレントディレクトリを検索していることに注意してください。**
```
student@cp: ̃/ingress-nginx$ helm install myingress .


NAME: myingress
LAST DEPLOYED: Wed May 19 22:24:27 2021
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:The ingress-nginx controller has been installed.
It may take a few minutes for the LoadBalancer IP to be available.
You can watch the status by running
'kubectl --namespace default get services -o wide -w myingress-ingress-nginx-controller'

An example Ingress that makes use of the controller:
<output_omitted>
```

**15. 現在、イングレスコントローラーが稼働していますが、ルールはまだありません。存在するリソースを表示します。wオプションを使用して、イングレスコントローラーサービスが表示されるのを確認します。利用可能になったら、ctrl-cで終了し、次のコマンドに進みます。**
```
student@cp: ̃$ kubectl get ingress --all-namespaces


No resources found
```
```
student@cp: ̃$ kubectl --namespace default get services -o wide -w myingress-ingress-nginx-controller


NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IPPORT(S)                      AGE   SELECTOR
myingress-ingress-nginx-controller   LoadBalancer   10.104.227.79   <pending>80:32558/TCP,443:30219/TCP   47s   app.kubernetes.io/component=controller,app.kubernetes.io/instance=myingress,app.kubernetes.io/name=ingress-nginx
```
```
student@cp: ̃$ kubectl get pod --all-namespaces |grep nginx


default      myingress-ingress-nginx-controller-mrqt5    1/1     Running   0      20s
default      myingress-ingress-nginx-controller-pkdxm    1/1     Running   0      62s
default      nginx-b68dd9f75-h6ww7                       1/1     Running   0      21h
```

**16. これで、HTTPヘッダーにマッチするルールをサービスに追加することができます。tarballからcourseファイルを確認することを忘れないでください。**
```
student@cp: ̃$ vim ingress.yaml
```

![Chap7-11](/uploads/7fbd9a44e7812897e3ca406f60acbd45/Chap7-11.png)

[ingress.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter7/Labfiles/ingress.yaml)


**17. 作成後、イングレスが動作していることを確認します。一致するヘッダーを渡さない場合は、404エラーが発生するはずです。**
```
student@cp: ̃$ kubectl create -f ingress.yaml


ingress.networking.k8s.io/ingress-test created
```
```
student@cp: ̃$ kubectl get ingress


NAME           CLASS    HOSTS             ADDRESS   PORTS   AGE
ingress-test   <none>   www.example.com             80      5s
```
```
student@cp: ̃$ kubectl get pod -o wide |grep myingress


myingress-ingress-nginx-controller-mrqt5   1/1     Running   0          8m9s    192.168.219.118cp   <none>           <none>
myingress-ingress-nginx-controller-pkdxm   1/1     Running   0          8m9s    192.168.219.118cp   <none>           <none>
```
```
student@cp: ̃/ingress-nginx$ curl 192.168.219.118


<html>
<head>
<title>404Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
<hr><center>nginx</center>
</body>
</html>
```

**18. イングレスサービスを確認し、また404エラーを期待して、アドミッションコントローラーを使用しないでください。**
```
student@cp: ̃/ingress-nginx$ kubectl get svc |grep ingress


myingress-ingress-nginx-controller             LoadBalancer   10.104.227.79    <pending>80:32558/TCP,443:30219/TCP   10m
myingress-ingress-nginx-controller-admission   ClusterIP      10.97.132.127    <none>443/TCP                      10m
```
```
student@cp: ̃/ingress-nginx$ curl 10.104.227.79


<html>
<head><title>404Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
<hr><center>nginx</center>
</body>
</html>
```

**19. ここで、一致するヘッダーを渡すと、デフォルトのウェブサーバーページが表示されるはずです。**
```
student@cp: ̃/ingress-nginx$ curl -H "Host: www.example.com" http://10.104.227.79


<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
<output_omitted>
```

**20. Linkerd用のingress podsにアノテーションを追加することができます。いくつか警告が出ますが、コマンドは動作します。**
```
student@cp: ̃/ingress-nginx$ kubectl get ds myingress-ingress-nginx-controller -o yaml  | \linkerd inject --ingress - | kubectl apply -f -


daemonset "myingress-ingress-nginx-controller" injected
Warning: resource daemonsets/myingress-ingress-nginx-controller is missing the
kubectl.kubernetes.io/last-applied-configuration annotation which is required
by kubectl apply. kubectl apply should only be used on resources created
declaratively by either kubectl create --save-config or kubectl apply. The
missing annotation will be patched automatically.
daemonset.apps/myingress-ingress-nginx-controller configured
```

**21. トップページに移動し、名前空間をdefaultに、リソースを
daemonset/myingress-ingress-nginx-controller.startを押して、さらにトラフィックをingressコントローラに渡し、GUIでトラフィックメトリクスを表示します。次のステップで追加された別のページを見ることができるように、topを実行させてください。**

![Chap7-12](/uploads/0b1e9519709f7efc1e278c33395e2b6f/Chap7-12.png)

**22. この時点で、さらに多くのウェブサーバーを追加していくことになります。もう1つ設定し、それを何度でも繰り返すことができます。まず、別のnginxサーバーをデプロイすることから始めます。ラベルを付けて、ポート80を公開します。**
```
student@cp: ̃/app2$ kubectl create deployment thirdpage --image=nginx


deployment.apps "thirdpage" created
```

**23. イングレスコントローラーが照合するためのラベルを割り当てます。ポッド名は一意であり、Tabキーで補完することができます。**
```
student@cp: ̃/app2$ kubectl label pod thirdpage-<tab> example=third
```

**24. 新しいサーバーをNodePortとして公開します。**
```
student@cp: ̃/app2$ kubectl expose deployment thirdpage --port=80 --type=NodePort


service/thirdpage exposed
```

**25. では、インストールをカスタマイズしていきます。新しいPodの内部でbashシェルを実行します。ポッド名の末尾は異なるものになります。コンテナ内にvimまたはエディタをインストールし、nginxのindex.htmlファイルを編集して、ウェブページのタイトルがThird Pageになるようにします。コマンドの出力の多くは、以下に示されていません。**
```
student@cp: ̃/app2$ kubectl exec -it thirdpage-<Tab> -- /bin/bash
```

**[コンテナ内]**

```
root@thirdpage-:/# apt-get update
```
```
root@thirdpage-:/# apt-get install vim -y
```
```
root@thirdpage-:/#vim /usr/share/nginx/html/index.html


<!DOCTYPEhtml>
<html>
<head>
<title>Third Page</title>     #<-- Edit this line
<style>
<output_omitted>
```
```
root@thirdpage-:/$exit
```
3rdpageサービスを指すように、イングレスルールを編集します。既存のホストスタンザをコピーして、ホストと名前を編集するのが最も簡単かもしれません。

**26.**  

```
student@cp: ̃/app2$ kubectl edit ingress ingress-test
```

![Chap7-13](/uploads/acd9a0f5f0a0b58fc0f90794d48246a0/Chap7-13.png)

[ingress-test](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter7/Labfiles/ingress-test)


**27. リモート・システムと同様にローカルでcurlを使用して2番目のHost:設定をテストし、<title>がデフォルトではないページを表示することを確認します。どちらかのノードのメインIPを使用します。Linkerd GUIに新しいTOラインが表示されるはずです。矢印のついた小さな青いボックスを選択すると、トラフィックが3ページ目に行くことがわかります。**
```
student@cp: ̃/app2$ curl -H "Host: thirdpage.org" http://10.128.0.7/


<!DOCTYPE html>
<html>
<head>
<title>Third Page</title>
<style>
<output_omitted>
```

![Chap7-14](/uploads/46dc54ffe7c727373268b5c756558af5/Chap7-14.png)

**28. サービスセレクタを編集するときに行ったように、イングレスルールを編集して別のサーバーを指すようにする方法を検討します。httpdサーバーを再度デプロイし、イングレスルールの編集だけでthirdpageから新しいhttpdサーバーへのトラフィックを変更するテストを行います。**


<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter7/Lab7-3.md)










