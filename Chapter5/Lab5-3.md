# 課題5.3: ConfigMapを使ったコンテナの構成

以前のラボでは、ロギングを処理するために 2 番目のコンテナを追加しました。これで、ConfigMap の使用について学びました。
を作成し、基本的なポッドを構成するために使用するストレージをアタッチします。

**1. 先ほどのシンプルなPodのYAMLを見直します。AmbassadorスタイルのロギングコンテナをPodに追加しましたが、ロギングを完全に構成していなかったことを思い出してください。**
```
student@cp: ̃$ cat basic.yaml


<output_omitted>
containers:
-name: webcont
image: nginx
ports:- 
containerPort: 80
- name: fdlogger
image: fluent/fluentd2.
```

**2. まず、各コンテナに共有ストレージを追加するところから始めましょう。ここではhostPathストレージクラスを使用して、PVと
PVCです。まず、ディレクトリを作成します。**
```
student@cp: ̃$ sudo mkdir /tmp/weblog
```

**3. ここで、hostPathストレージクラスにそのディレクトリを使用するための新しいPVを作成します。manualというstorageClassNameを使用し、その名前を使用するPVCのみがリソースをバインドできるようにします。**
```
student@cp: ̃$ vim weblog-pv.yaml
```

![Chap5-9](/uploads/cf8bc7f27b943b65217a2b22880f3151/Chap5-9.png)

[weblog-pv.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter5/Labfiles/weblog-pv.yaml)


**4. 作成し、新しいPVが存在し、Availableステータスが表示されていることを確認します。**
```
student@cp: ̃$ kubectl create -f weblog-pv.yaml


persistentvolume/weblog-pv-volume created
```
```
student@cp: ̃$ kubectl get pv weblog-pv-volume


NAME             CAPACITY ACCESS MODES  RECLAIM POLICYSTATUS        CLAIM   STORAGECLASS   REASON   AGE
weblog-pv-volume 100Mi    RWO           RetainAvailable             manual                  21s
```

**5. 次に、先ほど作成したPVを使用するためのPVCを作成します。**
```
student@cp: ̃$ vim weblog-pvc.yaml
```

![Chap5-10](/uploads/07ea0dcc4add485922f38f1ac8b60a13/Chap5-10.png)

[weblog-pvc.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter5/Labfiles/weblog-pvc.yaml)

**6. PVCを作成し、以前に作成したPVにBoundとして表示されることを確認します。**
```
student@cp: ̃$ kubectl create -f weblog-pvc.yaml


persistentvolumeclaim/weblog-pv-claim created
```
```
student@cp: ̃$ kubectl get pvc weblog-pv-claim


NAME             STATUS  VOLUME           CAPACITY ACCESS MODESSTORAGECLASS   AGE
weblog-pv-claim  Bound   weblog-pv-volume 100Mi    RWOmanual         79s
```

**7. ポッドにストレージを追加する準備が整いました。3つのセクションを編集します。最初のセクションは、ポッドにストレージを追加することを宣言し、次に、各コンテナにボリュームを利用できるようにする場所を指示するセクションを2つ追加します。**
```
student@cp: ̃$ vim basic.yaml
```
![Chap5-11](/uploads/b66e14661c5d4db7cb3285da8e8f6a1e/Chap5-11.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter5/Labfiles/basic.yaml)

**8. この時点で、再びポッドを作成することができます。シェルを作成すると、nginxのaccess.logはもはやstdoutを指すシンボリックリンクではなく、書き込み可能なゼロ長ファイルになっていることがわかります。ログファイルのtailfを実行したままにしておきます。**
```
student@cp: ̃$ kubectl create -f basic.yaml


pod/basicpod created
```
```
student@cp: ̃$ kubectl exec -c webcont -it basicpod -- /bin/bash
```

**[コンテナ内]**
```
root@basicpod:/#ls -l /var/log/nginx/access.log


-rw-r--r--1 root root 0 Oct 18 16:12 /var/log/nginx/access.log
```
```
root@basicpod:/#tail -f /var/log/nginx/access.log
```

**[コンテナ内ここまで]**
<br>
<br>
**[コントロールプレーンノードに戻る]**

**9. cpノードへの2つ目の接続を開きます。まだポッドを公開するサービスを設定していないため、ポッドのIPを使用します。**
```
student@cp: ̃$ kubectl get pods -o wide


NAME     READY STATUS   RESTARTS  AGE    IP               NODENOMINATED NODE
basicpod 2/2   Running  0         3m26s  192.168.213.181  cp<none>
```

**10. curlを使用して、Webサーバーのウェルカムページを表示します。コマンドが完了すると、ログに新しいエントリーが追加されているのがわかるはずです。GETの直後に、成功を示す200応答が表示されます。ctrl-cとexitを使用して、ホストシェルのプロンプトに戻ることができます。**
```
student@cp: ̃$ curl http://192.168.213.181


<!DOCTYPE html>
<html><head><title>Welcome to nginx!</title>
<output_omitted
```

**[コンテナ内表示]**
```
192.168.32.128- - [18/Oct/2018:16:16:21 +0000] ”GET / HTTP/1.1” 200 612 ”-” ”curl/7.47.0” ”-”
```

**11. Webcont コンテナが PV に書き込んでいることがわかったので、そのディレクトリをソースとして使用するようにロガーを設定します。より柔軟にするために、configMap を使って fluentd を設定します。
Fluentdにはデータの入出力のためのオプションがたくさんあります。ここでは、webcont コンテナのファイルから読み込み、fdlogger コンテナの標準出力に書き込むことにします。データの設定の詳細は、こちらのfluentdのドキュメントに記載されています： https://docs.fluentd.org/v1.0/categories/config-file
**
```
student@cp: ̃$ vim weblog-configmap.yaml
```

![Chap5-12](/uploads/e4b3283ba58e1daaefb2fe764506b3b2/Chap5-12.png)

[weblog-configmap.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter5/Labfiles/weblog-configmap.yaml)

**12. 新しいconfigMapを作成します。**
```
student@cp: ̃$ kubectl create -f weblog-configmap.yaml


configmap/fluentd-config created
```

**13. basicpodの両方のコンテナのログを表示します。起動情報が表示されるはずですが、HTTPトラフィックは表示されません。**
```
student@cp: ̃$ kubectl logs basicpod webcont


/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh10-listen-on-ipv6-by-default.sh: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
```
```
student@cp: ̃$  kubectl logs basicpod fdlogger


2020-09-02 19:32:59 +0000 [info]: reading config file path="/etc/fluentd-config/fluentd.conf"
2020-09-02 19:32:59 +0000 [info]: starting fluentd-0.12.29
2020-09-02 19:32:59 +0000 [info]: gem'fluent-mixin-config-placeholders'version'0.4.0'
2020-09-02 19:32:59 +0000 [info]: gem'fluent-mixin-plaintextformatter'version'0.2.6'
<output_omitted>
<source>@type tail
format none
path /var/log/access.log
<output_omitted>
```

**14. ここで、fluentdコンテナがconfigmapをボリュームとしてマウントし、configファイル内の変数を参照するように、pod yamlファイルを編集します。ポッドへのボリューム宣言、envパラメータ、fluentdコンテナへのボリュームのマウントという3つの領域を追加することになります。**
```
student@cp: ̃$ vim basic.yaml
```
![Chap5-13](/uploads/33e163938c46cd54303a05483e8d355b/Chap5-13.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter5/Labfiles/basic-2.yaml)

**15. この時点で、ポッドを削除して再作成することで、configmapが新しいポッドで使用されるようになるなどの変更を行うことができます。**
```
student@cp: ̃$ kubectl delete pod basicpod


pod "basicpod" deleted
```
```
student@cp: ̃$ kubectl create -f basic.yaml


pod/basicpod created
```
```
student@cp: ̃$ kubectl get pod basicpod -o wide


NAME       READY   STATUS    RESTARTS   AGE   IP               NODE     NOMINATED....
basicpod   2/2     Running   0          8s    192.168.171.122  worker   <none>   ....
```

**16. curlを数回使用して、basicpodが提供するデフォルトのページを見ます。**
```
student@cp: ̃$ curl http://192.168.171.122


<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>body 
{<output_omitted>
```

**17. 両方のコンテナのログを見ます。標準的な起動情報に加えて、先ほど使用したcurlコマンドからのHTTPリクエストもfdlogger出力の最後に表示されているはずです。**
```
student@cp: ̃$ kubectl logs basicpod webcont


/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/
10-listen-on-ipv6-by-default.sh10-listen-on-ipv6-by-default.sh: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
```
```
student@cp: ̃$  kubectl logs basicpod fdlogger


2020-09-02 19:32:59 +0000 [info]: reading config file path="/etc/fluentd-config/fluentd.conf"
2020-09-02 19:32:59 +0000 [info]: starting fluentd-0.12.29
2020-09-02 19:32:59 +0000 [info]: gem'fluent-mixin-config-placeholders'version'0.4.0'
2020-09-02 19:32:59 +0000 [info]: gem'fluent-mixin-plaintextformatter'version'0.2.6'

<output_omitted>
<source>@type 
tailformat 
nonepath /var/log/access.log
<output_omitted>

2020-09-02 19:47:38 +0000 count.format1: {"message":"192.168.219.64 - - [02/Sep/2020:19:47:38+0000] \"GET / HTTP/1.1\" 200 612 \"-\" \"curl/7.58.0\" \"-\""}
2020-09-02 19:47:41 +0000 count.format1: {"message":"192.168.219.64 - - [02/Sep/2020:19:47:41+0000] \"GET / HTTP/1.1\" 200 612 \"-\" \"curl/7.58.0\" \"-\""}
2020-09-02 19:47:47 +0000 count.format1: {"message":"192.168.219.64 - - [02/Sep/2020:19:47:47+0000] \"GET / HTTP/1.1\" 200 612 \"-\" \"curl/7.58.0\" \"-\""}
```

<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter5/Lab5-4.md)









