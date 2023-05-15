# 課題5.2: デプロイメントを構成する。ストレージのアタッチ

Kubernetesでアクセスできるストレージにはいくつかの種類があり、ストレージの柔軟性はスケーラビリティに不可欠です。この演習では、NFSサーバーを構成します。NFSサーバーでは、新しい永続ボリューム（pv）と、それを使用する永続ボリューム請求（pvc）を作成することになります。

**1. pv と pvc の YAML サンプルファイルを http://kubernetes.io/docs と http://kubernetes.io/blog で検索してください。**

**2. cpノードでNFSをセットアップするには、tarボールのCreateNFS.shスクリプトを使用します。このスクリプトは、サーバーの設定、エクスポート
/opt/sfwを作成し、/opt/sfw/hello.txtというファイルを作成します。tarファイルを解凍した場所を覚えていない場合は、findコマンドでファイルの場所を特定します。この例では、$HOMEディレクトリに絞り込んで検索しています。環境に応じて変更してください。tarfileの複数のサブディレクトリに同じファイルがある場合があります。**
```
student@cp: ̃$ find $HOME -name CreateNFS.sh


<some_path>/CreateNFS.sh
```
```
student@cp: ̃$ cp <path_from_output_above>/CreateNFS.sh $HOME
```
```
student@cp: ̃$ bash $HOME/CreateNFS.sh


Hit:1http://us-central1.gce.archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://us-central1.gce.archive.ubuntu.com/ubuntu xenial-updates InRelease [102 kB]
<output_omitted>
Should be ready. Test here and second node
Export list for localhost:
/opt/sfw *
```

**3. 2台目のノードからリソースをマウントしてテストします。クライアントソフトウェアをインストールすることから始めます。**
```
student@worker: ̃$ sudo apt-get -y install nfs-common nfs-kernel-server


<output_omitted>
```

**4. テストでは、2番目のノードからshowmountを使用してエクスポートされたディレクトリを確認することができます。**
```
student@worker: ̃$ showmount -e cp #<-- Edit to be first node’s name or IP


Export list for cp:
/opt/sfw *
```

**5. ディレクトリをマウントします。etc/fstabを編集しない限り、永続的なマウントにはならないことに注意してください。ノード名をcpノードの名前に変更します。**
```
student@worker: ̃$ sudo mount cp:/opt/sfw /mnt
```

**6. スクリプトで作成されたhello.txtファイルが表示できることを確認する。**
```
student@worker: ̃$ ls -l /mnt


total 4-rw-r--r-- 1 root root 9 Sep 28 17:55 
hello.txt
```

**7. cpノードに戻り、PersistentVolumeという種類を持つオブジェクトのYAMLファイルを作成します。同梱のサンプル・ファイルでは、server: パラメータを編集する必要があります。cpサーバーのホスト名と、前のステップで作成したディレクトリを使用します。構文のみがチェックされるので、名前やディレクトリが正しくなくてもエラーにはなりませんが、間違ったリソースを使用したPodは起動しません。なお、accessModesは現在のところ実際のアクセスには影響しないので、通常はラベルとして使用します。**
```
student@cp: ̃$ find $HOME -name PVol.yaml


<some_long_path>/PVol.yaml
```
```
student@cp: ̃$ cp <path_output_from_above>/PVol.yaml $HOME
```
```
student@cp: ̃$ vim PVol.yaml
```

![Chap5-6](/uploads/77d05eb5b60f93b7c9af95f7acda3da1/Chap5-6.png)

[PVol.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter5/Labfiles/PVol.yaml)

**8. pvvol-1という名前の新しい1Giボリュームを作成し、確認します。ステータスが「Available」と表示されていることに注意してください。先ほど、イメージレジストリ用に2つの永続ボリュームを作成したことを思い出してください。**
```
student@cp: ̃$ kubectl create -f PVol.yaml


persistentvolume/pvvol-1 created
```
```
student@cp: ̃$ kubectl get pv


NAME             CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASSREASON  AGE↪→
pvvol-1          1Gi        RWX            Retain           Available4s
registryvm       200Mi      RWO            Retain           Bound       default/nginx-claim04d
task-pv-volume   200Mi      RWO            Retain           Bound       default/registry-claim04d
```

**9. 新しいボリュームができたので、それをPodで使用するために永続ボリューム請求（pvc）を使用することにします。ローカルレジストリから2つの既存のクレームがあるはずです。**
```
student@cp: ̃/$ kubectl get pvc


NAME              STATUS    VOLUME           CAPACITY   ACCESS MODES   STORAGECLASS   AGE
nginx-claim0      Bound     registryvm       200Mi      RWO                           4d
registry-claim0   Bound     task-pv-volume   200Mi      RWO                           4d
```

**10. PersistentVolumeClaim という種類の yaml ファイルを作成またはコピーします。**
```
student@cp: ̃$ vim pvc.yaml
```

![Chap5-7](/uploads/1ede4411250821e491ab86514de1e252/Chap5-7.png)

[pvc.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter5/Labfiles/pvc.yaml)

**11. 新しいpvcステータスを作成し、バインドされていることを確認します。200Miが提案されたにもかかわらず、サイズが1Giであることに注意してください。少なくともそのサイズのボリュームしか使用できないため、少なくともそのサイズのスペースがある最初のボリュームが選択されました。**
```
student@cp: ̃$ kubectl create -f pvc.yaml


persistentvolumeclaim/pvc-onecreated
```
```
student@cp: ̃$kubectl get pvc


NAME          STATUS    VOLUME       CAPACITY   ACCESS MODES   STORAGECLASS   AGE
nginx-claim0      Bound     registryvm       200Mi      RWO                           4d
pvc-one           Bound     pvvol-1          1Gi        RWX                           4sregistry-claim0   Bound     task-pv-volume   200Mi      RWO                           4d
```

**12. 次に、物理ボリュームのステータスを見ます。バインドされていると表示されるはずです。**
```
student@cp: ̃$ kubectl get pv


NAME           CAPACITY ACCESS MODES RECLAIM POLICY STATUSCLAIM      STORAGECLASS   REASON    AGE
pvvol-1        1Gi      RWX          Retain         Bounddefault/pvc-one                     14m
registryvm     200Mi    RWO          Retain         Bounddefault/nginx-claim0                4dtask-pv-volume 200Mi    RWO          Retain         Bounddefault/registry-claim0             4d
```

**13. simpleapp.yaml ファイルを編集して、2 つの新しいセクションを追加します。もう1つのセクションは、デプロイメント全般にボリュームを追加するもので、configMapボリュームセクションの後に置くことができます。**
```
student@cp: ̃$ vim $HOME/app1/simpleapp.yaml
```

![Chap5-8](/uploads/aa5ebae2ab2fae35d8f1eb767343e8cc/Chap5-8.png)

[simpleapp.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter5/Labfiles/simpleapp-4.yaml)

**14. デプロイメントを削除して再作成する。**
```
student@cp: ̃$ kubectl delete deployment try1 ; kubectl create -f $HOME/app1/simpleapp.yaml


deployment.apps "try1" deleted
deployment.apps/try1 created
```

**15. デプロイメント内のいずれかのポッドの詳細を表示すると、/opt以下にマウントされたnfs-volが表示されるはずです。ポッド名を使用する場合は、タブキーによるコマンドライン補完を使用すると便利です。**
```
student@cp: ̃$ kubectl describe pod try1-594fbb5fc7-5k7sj


<output_omitted>
Mounts:/etc/cars from car-vol (rw)
/opt from nfs-vol (rw)
/var/run/secrets/kubernetes.io/serviceaccount from default-token-j7cqd (ro)
<output_omitted
```


<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter5/Lab5-3.md)
