# 課題3.2: ローカルリポジトリの設定

アカウントを作成し、アプリケーションをhttps://hub.docker.com やhttps://artifacthub.io/ にアップロードして世界と共有することもできますが、ここでは代わりにローカルリポジトリを作成し、クラスターのノードで利用できるようにします。

**1. 本コースの tarball に含まれるeasyregistry.yamlファイルを使用して、簡単なレジストリを作成します。以下の例のように find によって返されるパスに存在するファイルを使用します。**
```
student@cp:˜/app1$ find $HOME -name easyregistry.yaml

<some_long_path>/easyregistry.yaml
```
```
student@cp:˜/app1$ kubectl create -f <path_from_output_above>

service/nginx created
service/registry created
deployment.apps/nginx created
persistentvolumeclaim/nginx-claim0 created
Warning: spec.template.spec.containers[0].ports[0]: hostIP set without hostPort: {Name: HostPort:0 ContainerPort:5000 Protocol:TCP HostIP:127.0.0.1}
deployment.apps/registry created
persistentvolumeclaim/registry-claim0 created
persistentvolume/vol1 created
persistentvolume/vol2 created

```

<br>

**2. 新しいレジストリ・サービスのClusterIPをメモしておきます。以下の例では、10.97.40.62です。**
```
student@cp:˜/app1$ kubectl get svc | grep registry

registry  ClusterIP   10.97.40.62   <none>    5000/TCP   5m35s

```

<br>

**3. そのリポジトリが動作していることを確認します。接続が失敗する場合は、ファイアウォールの問題の可能性があります。GCE を使用してノードを運用している場合、インスタンスが VPC セットアップを使用し、すべてのポートへの通信が許可されていることを確認してください。AWS を使用している場合も、すべてのポートへの通信が許可されていることを確認してください。
次の例において curl コマンドで指定する IP アドレスは、前のコマンドで見つけたlocalrepo サービスのものに変更し、ポート番号は 5000 にします。**
```
student@cp:˜/app1$ curl 10.97.40.62:5000/v2/_catalog

{"repositories":[]}
```

<br>

**4. podman を非 TLS のリポジトリで動作できるように設定します。この設定方法は、使用するコンテナエンジンに依存します。今回の設定では、/etc/containerd/config.tomlファイルを編集して、先ほど作成したレジストリを追加します。
ローカルリポジトリをセットアップするためのスクリプト local-repo-setup.sh を tar ファイルに同梱しています。**
```
student@cp:˜/app1$ find $HOME -name local-repo-setup.sh
student@cp:˜/app1$ cp $HOME/LFD459/SOLUTIONS/s_03/local-repo-setup.sh $HOME
student@cp:˜/app1$ chmod +x $HOME/local-repo-setup.sh
student@cp:˜/app1$ . $HOME/local-repo-setup.sh     # dot <space> scriptname to set correct variables

. local-repo-setup.sh
Configuring local repo, Please standby
[[registry]]
location = "10.97.40.62:5000"
insecure = true
[plugins."io.containerd.grpc.v1.cri".registry.mirrors."*"]
endpoint = ["http://10.97.40.62:5000"]
Local Repo configured, follow the next steps
```

<br>

**5. hub.docker.comから代表的なイメージをダウンロードし、タグを付けます。$repo 変数を用いてレジストリの IP とポートを含んだ形式で、イメージにタグを付けます。**
```
student@cp:˜app1/$ sudo podman pull docker.io/library/alpine

Resolved "alpine" as an alias (/etc/containers/registries.conf.d/000-shortnames.conf)
Trying to pull docker.io/library/alpine:latest...
Getting image source signatures
Copying blob 540db60ca938 done
Copying config 6dbb9cc540 done
Writing manifest to image destination
Storing signatures
6dbb9cc54074106d46d4ccb330f2a40a682d49dda5f4844962b7dce9fe44aaec
```
```
student@cp:˜/app1$ sudo podman tag alpine $repo/tagtest

```

<br>

**6. 新しくタグ付けしたイメージをローカルレジストリにプッシュします。an HTTP request to an HTTPS client に関連したエラーが発生した場合、/etc/containers/registry.confファイルを正しく編集し、サービスを再起動してください。**
```
student@cp:˜/app1$ sudo podman push $repo/tagtest

Getting image source signatures
Copying blob b2d5eeeaba3a done
Copying config 6dbb9cc540 done
Writing manifest to image destination
Storing signatures
```

<br>

**7. ローカルリポジトリからイメージをプルできることを確認するためのテストを行います。まず、ローカルにキャッシュされたイメージを削除することから始めます。**
```
student@cp:˜/app1$ sudo podman image rm alpine

Untagged: docker.io/library/alpine:latest
```
```
student@cp:˜/app1$ sudo podman image rm $repo/tagtest

Untagged: 10.97.40.62:5000/tagtest:latest
Deleted: 6dbb9cc54074106d46d4ccb330f2a40a682d49dda5f4844962b7dce9fe44aaec

```

<br>

**8. ローカルレジストリからイメージをプルします。より新しいイメージがダウンロードされるはずです。**
```
student@cp:˜/app1$ sudo podman pull $repo/tagtest

Trying to pull 10.97.40.62:5000/tagtest:latest...
Getting image source signatures
Copying blob 74782b667c7d done
Copying config 6dbb9cc540 done
Writing manifest to image destination
Storing signatures
6dbb9cc54074106d46d4ccb330f2a40a682d49dda5f4844962b7dce9fe44aaec

```

<br>

**9.ワーカーノードが cp サーバー上で動作するレジストリを使用するように設定します。ワーカーノードに接続し local-repo-setup.sh を実行します**

**ワーカーノードで実施**

```
student@worker:˜$ find $HOME -name local-repo-setup.sh
student@worker:˜$ cp LFD459/SOLUTIONS/s_03/local-repo-setup.sh $HOME
student@worker:˜$ chmod +x $HOME/local-repo-setup.sh
student@worker:˜$ . local-repo-setup.sh     # dot <space> scriptname to set correct variables
student@worker:˜$ sudo podman pull $repo/tagtest     # if needed export repo=10.97.40.62:5000

. local-repo-setup.sh
Configuring local repo, Please standby
[[registry]]
location = "10.97.40.62:5000"
insecure = true
[plugins."io.containerd.grpc.v1.cri".registry.mirrors."*"]
endpoint = ["http://10.97.40.62:5000"]

Local Repo configured, follow the next steps

Trying to pull 10.97.40.62:5000/tagtest:latest...
Getting image source signatures
Getting image source signatures
Copying blob 74782b667c7d done
Copying config 6dbb9cc540 done
Writing manifest to image destination
Storing signatures
a313e647ae05302fc54b57065c250ff58d2f580fab7b7625949651b141d9fca7

```

<br>

**10. すべてのノード上で podman がそのリポジトリを使えることが確認できました。次に Kubernetes に対して新しいリポジトリに関する設定が行われていることを確認する必要があります。最も簡単な方法は すべて のノードを再起動することです。再起動に伴い接続が切れたらログインし直します。**
```
student@cp:˜$ sudo reboot
```
```
student@worker:˜$ sudo reboot
```

<br>

**11. 良いアドミニストレータとして設定が永続的に有効であることを確認するため、再起動後にリポジトリが動作することをテストしてください。再起動後、kube-apiserver が完全に起動するまでに 1～2 分かかることがありますので、ご注意ください。変数$repo が設定されていない場合は、.bashrcの source ステートメントを確認してください。**
```
student@cp:˜$ curl $repo/v2/_catalog

{"repositories":[]}

```

<br>

**12. podman tag を使って simpleapp のイメージを割り当て、ローカルレジストリにそのイメージをプッシュします。そのイメージと依存イメージは、ローカルリポジトリにプッシュする必要があります。**
```
student@cp:˜/app1$ sudo podman tag simpleapp $repo/simpleapp
```
```
student@cp:˜/app1$ sudo podman push $repo/simpleapp

Getting image source signatures
Copying blob 47458fb45d99 done
Copying blob a3c1026c6bcc done
Copying blob f1d420c2af1a done
Copying blob 461719022993 done
Copying blob d35c5bda4793 done
Copying blob 46829331b1e4 done
Copying blob ceee8816bb96 done
Copying blob da7b0a80a4f2 done
Copying blob e571d2d3c73c done
Copying blob 5c2db76bc949 done
Copying config a313e647ae done
Writing manifest to image destination
Storing signatures

```

<br>

**13. cp と worker の両方から、そのイメージがリポジトリに存在することを確認します。**
```
student@cp:˜$ curl $repo/v2/_catalog

{"repositories":["simpleapp"]}

```
```
student@worker:˜$ curl $repo/v2/_catalog

{"repositories":["simpleapp"]}

```

<br>

**14. cp ノードに戻り、Kubernetes に複数のレプリカで simpleapp をデプロイします。その Deployment の名前はtry1 とします。その後、レプリカ数が 6 になるようにその Deployment をスケールさせます。cp と worker の両ノードに Pod がデプロイされるまで、レプリカの数を増やしていきます。**
```
student@cp:˜$ kubectl create deployment try1 --image=$repo/simpleapp

deployment.apps/try1 created
```
```
student@cp:˜$ kubectl scale deployment try1 --replicas=6

deployment.apps/try1 scaled
```
```
student@cp:˜$ kubectl get pod -o wide

NAME                     READY STATUS  RESTARTS AGE IP              NODE ....
basicpod                 1/1   Running 0        20m 192.168.95.15   worker ....
registry-ddf6bcb7c-b8wcr 1/1   Running 0        16m 192.168.95.16   worker ....
try1-55f675ddd-28vgs     1/1   Running 0        17s 192.168.95.30   worker ....
try1-55f675ddd-2nrsj     1/1   Running 0        17s 192.168.95.26   worker ....
try1-55f675ddd-4vzt7     1/1   Running 0        17s 192.168.219.100 cp ....
<output_omitted>

※すべてRunningになるまで数分かかる場合があります。
```

<br>

**15. workerノードでは sudo crictl ps を使用して、simpleapp のコンテナが実行されていることを確認します。podman にも ps オプションがありますが、podman を使う場合は cri-o がコンテナランタイムとしてコンテナを実行します。スケジューラは通常、ノード間で Pod 数のバランスを取ります。cp ノードにはすでにいくつかの Pod が実行されているので、新しい Pod は worker ノード上に存在する可能性があり、Pod の数は変化します。**

**注意！！テキストに記載されている以下手順は不要です**

エラーメッセージを避けるために、最初に crictl を設定する必要がある場合があります。次の例ではバックスラッシュを省略し、以下のコマンドを 1 行で入力することもできます。

student@worker:˜$ sudo crictl config \  
--set runtime-endpoint=unix:///run/containerd/containerd.sock \  
--set image-endpoint=unix:///run/containerd/containerd.sock  
<br>

**ここから実行してください**
```
student@worker:˜$ sudo crictl ps | grep simple

855750df82cd4 10.97.177.111:5000/
simpleapp@sha256:f7fc297b3c20c47c506896ee13f4d7f13b4c4c0ee0fafd2ab88c9809b2a1aed6 15 minutes ago
Running simpleapp                            0                    6e31ba7491117
237af1260265a 10.97.177.111:5000/
simpleapp@sha256:f7fc297b3c20c47c506896ee13f4d7f13b4c4c0ee0fafd2ab88c9809b2a1aed6 15 minutes ago
Running simpleapp                            0                    bc0d63564cf49
d0ae2910cf8b8 10.97.177.111:5000/
simpleapp@sha256:f7fc297b3c20c47c506896ee13f4d7f13b4c4c0ee0fafd2ab88c9809b2a1aed6 15 minutes ago
Running simpleapp                            0                    b9bb90e04bec1
046a0c439fa43 10.97.177.111:5000/
simpleapp@sha256:f7fc297b3c20c47c506896ee13f4d7f13b4c4c0ee0fafd2ab88c9809b2a1aed6 15 minutes ago
Running simpleapp                            0                    fe464425e41b1

```

<br>

**16. cp ノードに戻ります。try1 Deployment を YAML として保存します。**
```
student@cp:˜/app1$ cd $HOME/app1/
```
```
student@cp:˜/app1$ kubectl get deployment try1 -o yaml > simpleapp.yaml

```

<br>

**17. YAML ファイルを使用してtry1 Deployment を削除し、再作成します。Deployment が期待通りの 6 つのレプリカで実行されていることを確認します。**
```
student@cp:˜$ kubectl delete deployment try1

deployment.apps "try1" deleted
```
```
student@cp:˜/app1$ kubectl create -f simpleapp.yaml

deployment.apps/try1 created
```
```
student@cp:˜/app1$ kubectl get deployment

NAME     READY UP-TO-DATE AVAILABLE AGE
nginx    1/1   1          1         15m
registry 1/1   1          1         15m
try1     6/6   6          6         5s

```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter3/Lab3-3.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)


