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

****
