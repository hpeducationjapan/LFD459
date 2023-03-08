# 課題3.2: ローカルレポを設定する

アカウントを作成し、アプリケーションを https://hub.docker.com や https://artifacthub.io/ にアップロードして世界と共有することもできますが、ここでは代わりにローカルリポジトリを作成し、クラスタのノードで利用できるようにすることにします。

**1. コースの tarball に含まれる easyregistry.yaml ファイルを使用して、簡単なレジストリを作成します。によって返されるパスを使用します。を見つけることができます。これは、以下の出力で見つかるものと異なる可能性があります。**
```
student@cp:˜/app1$ find $HOME -name easyregistry.yaml

<some_long_path>/easyregistry.yaml

student@cp:˜/app1$ kubectl create -f <path_from_output_above>

service/nginx created
service/registry created
deployment.apps/nginx created
persistentvolumeclaim/nginx-claim0 created
deployment.apps/registry created
persistentvolumeclaim/registry-claim0 created
persistentvolume/vol1 created
persistentvolume/vol2 created

```

<br>

**2. 新しいレジストリ・サービスのClusterIPをメモしておきます。以下の例では、10.97.40.62です。**
```
student@cp:˜/app1$ kubectl get svc | grep registry

registry ClusterIP 10.97.40.62 <none> 5000/TCP,8080/TCP 5m35s

```

<br>

**3. レポが動作していることを確認します。接続がハングアップする場合は、ファイアウォールの問題である可能性があることに注意してください。GCEを使用してノードを実行している場合、インスタンスがVPCセットアップを使用し、すべてのポートが許可されていることを確認してください。AWSを使用している場合は、すべてのポートが許可されていることを確認してください。
IPアドレスは、前のコマンドで見つけたlocalrepoサービスのものに編集し、リストされたポートは5000にします。**
```
student@cp:˜/app1$ curl 10.97.40.62:5000/v2/_catalog

{"repositories":[]}
```

<br>

**4.	Podmanを非TLSリポジトリで動作するように設定します。これを行う方法は、使用するコンテナエンジンに依存します。今回の設定では、/etc/containerd/config.tomlファイルを編集して、先ほど作成したレジストリを追加します。
ローカルリポジトリをセットアップするためのスクリプトを tar ball local-repo-setup.sh に同梱しています。**
```
student@cp:˜/app1$ find $HOME -name local-repo-setup.sh
student@cp:˜/app1$ cp LFD459/SOLUTIONS/s_03/local-repo-setup.sh $HOME
student@cp:˜/app1$ chmod +x $HOME/local-repo-setup.sh
student@cp:˜/app1$ . local-repo-setup.sh # dot <space> scriptname to set correct variables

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

**5. hub.docker.com から典型的なイメージをダウンロードし、タグを付けます。レジストリのIPとポートを使用して、イメージにタグを付けます。repo変数です。**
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

student@cp:˜/app1$ sudo podman tag alpine $repo/tagtest

```

<br>

**6. 新しくタグ付けされた画像をローカルレジストリにプッシュします。HTTPSクライアントへのHTTPリクエストに関するエラーが発生した場合は、/etc/containers/registry.confファイルを正しく編集し、サービスを再起動したことを確認します。**
```
student@cp:˜/app1$ sudo podman push $repo/tagtest

Getting image source signatures
Copying blob b2d5eeeaba3a done
Copying config 6dbb9cc540 done
Writing manifest to image destination
Storing signatures
```

<br>

**7. ローカルリポジトリからも画像を引き出せることを確認するために、テストを行います。まず、ローカルにキャッシュされた画像を削除することから始めます。**
```
student@cp:˜/app1$ sudo podman image rm alpine

Untagged: docker.io/library/alpine:latest

student@cp:˜/app1$ sudo podman image rm $repo/tagtest

Untagged: 10.97.40.62:5000/tagtest:latest
Deleted: 6dbb9cc54074106d46d4ccb330f2a40a682d49dda5f4844962b7dce9fe44aaec

```

<br>

**8. ローカルレジストリからイメージを引き出します。より新しいイメージのダウンロードを報告するはずです。**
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

**9.ワーカー（2台目）ノードがcpサーバー上で動作するレジストリを使用するように設定する。ワーカーノードに接続します。**
```
student@worker:˜$ find $HOME -name local-repo-setup.sh
student@worker:˜$ cp LFD459/SOLUTIONS/s_03/local-repo-setup.sh $HOME
student@worker:˜$ chmod +x $HOME/local-repo-setup.sh
student@worker:˜$ . local-repo-setup.sh # dot <space> scriptname to set correct variables
student@worker:˜$ sudo podman pull $repo/tagtest # if needed export repo=10.97.40.62:5000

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

**10. すべてのノードのpodmanがリポジトリを使えることがわかったので、Kubernetesが新しいリポジトリと設定について知っていることを確認する必要があります。最も簡単な方法は、すべてのノードを再起動することです。接続が終了したらログインし直します。**
```
student@cp:˜$ sudo reboot

student@worker:˜$ sudo reboot
```

<br>

**11. リブート後にレポが動作することをテストしてください。再起動後、kube-apiserverが完全に起動するまでに1～2分かかることがあるので注意してください。repo変数が設定されていない場合は、.bashrcのsourceステートメントを確認してください。**
```
student@cp:˜$ curl $repo/v2/_catalog

{"repositories":[]}

```

<br>

**12. podman tagを使ってsimpleappのイメージを割り当て、それをローカルレジストリにプッシュします。イメージと依存イメージは、ローカルリポジトリにプッシュする必要があります。**
```
student@cp:˜/app1$ sudo podman tag simpleapp $repo/simpleapp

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

**13.	cpとworkerの両方から、画像がリポジトリにあることを確認する。**
```
student@cp:˜$ curl $repo/v2/_catalog

{"repositories":["simpleapp"]}

```

<br>

**14.	cpノードに戻り、Kubernetesにsimpleappを複数のレプリカでデプロイします。デプロイの名前はtry1です。レプリカが6個になるようにスケールする。cpとworkerの両方にPodが展開されるまで、レプリカの数を増やす。**
```
student@cp:˜$ kubectl create deployment try1 --image=$repo/simpleapp

deployment.apps/try1 created

student@cp:˜$ kubectl scale deployment try1 --replicas=6

deployment.apps/try1 scaled

student@cp:˜$ kubectl get pod -o wide

NAME READY STATUS RESTARTS AGE IP NODE ....
basicpod 1/1 Running 0 20m 192.168.95.15 worker ....
registry-ddf6bcb7c-b8wcr 1/1 Running 0 16m 192.168.95.16 worker ....
try1-55f675ddd-28vgs 1/1 Running 0 17s 192.168.95.30 worker ....
try1-55f675ddd-2nrsj 1/1 Running 0 17s 192.168.95.26 worker ....
try1-55f675ddd-4vzt7 1/1 Running 0 17s 192.168.219.100 cp ....
<output_omitted>

```

<br>

**15. 2番目のノードでは、sudo crictl psを使用して、simpleappのコンテナが実行されていることを確認します。Podmanにオプションがあっても、cri-oが私たちに代わってコンテナを実行しています。スケジューラは通常、ノード間でポッド数のバランスを取ります。cpにはすでにいくつかのPodが実行されているので、新しいPodはWorker上にある可能性があり、返されるPodの数は変化します。
エラーメッセージを避けるために、最初にcrictlを設定する必要がある場合があります。バックスラッシュを省略し、コマンドを1行で入力することもできます。**
```
student@worker:˜$ sudo crictl config \
--set runtime-endpoint=unix:///run/containerd/containerd.sock \
--set image-endpoint=unix:///run/containerd/containerd.sock

student@worker:˜$ sudo crictl ps | grep simple

855750df82cd4 10.97.177.111:5000/
simpleapp@sha256:f7fc297b3c20c47c506896ee13f4d7f13b4c4c0ee0fafd2ab88c9809b2a1aed6 15 minutes ago
Running simpleapp 0 6e31ba7491117
237af1260265a 10.97.177.111:5000/
simpleapp@sha256:f7fc297b3c20c47c506896ee13f4d7f13b4c4c0ee0fafd2ab88c9809b2a1aed6 15 minutes ago
Running simpleapp 0 bc0d63564cf49
d0ae2910cf8b8 10.97.177.111:5000/
simpleapp@sha256:f7fc297b3c20c47c506896ee13f4d7f13b4c4c0ee0fafd2ab88c9809b2a1aed6 15 minutes ago
Running simpleapp 0 b9bb90e04bec1
046a0c439fa43 10.97.177.111:5000/
simpleapp@sha256:f7fc297b3c20c47c506896ee13f4d7f13b4c4c0ee0fafd2ab88c9809b2a1aed6 15 minutes ago
Running simpleapp 0 fe464425e41b1

```

<br>

**16. cpノードに戻ります。try1デプロイメントをYAMLとして保存します。**
```
student@cp:˜/app1$ cd $HOME/app1/

student@cp:˜/app1$ kubectl get deployment try1 -o yaml > simpleapp.yaml

```

<br>

**17. YAML ファイルを使用して try1 配置を削除し、再作成します。デプロイが期待通りの 6 つのレプリカで実行されていることを確認します。**
```
student@cp:˜$ kubectl delete deployment try1

deployment.apps "try1" deleted

student@cp:˜/app1$ kubectl create -f simpleapp.yaml

deployment.apps/try1 created

student@cp:˜/app1$ kubectl get deployment

NAME READY UP-TO-DATE AVAILABLE AGE
nginx 1/1 1 1 15m
registry 1/1 1 1 15m
try1 6/6 6 6 5s

```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter3/Lab3-3.md)


