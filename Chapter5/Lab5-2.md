# 課題5.2: Deployment を構成する: ストレージのアタッチ

Kubernetes でアクセスできるストレージにはいくつかの種類があり、ストレージの柔軟性はスケーラビリティに不可欠です。この演習では、NFS サーバーを構成します。NFS サーバーでは、新しい PersistentVolume (pv) と、それを使用する PersistentVolumeClaim
(pvc) を作成することになります。

**1.  pv と pvc の YAML サンプルファイルを http://kubernetes.io/docs と ttp://kubernetes.io/blog で検索してください。**

**2. cp ノードで NFS をセットアップするには、tar ボールの CreateNFS.shスクリプトを使用します。このスクリプトは、サーバーの設定、エクスポート/opt/sfwを作成し、/opt/sfw/hello.txtというファイルを作成します。tar ファイルを解凍した場所を覚えていない場合は、find コマンドでファイルの場所を特定します。この例では、$HOME ディレクトリに絞り込んで検索しています。環境に応じて変更してください。tarfile の複数のサブディレクトリに同じファイルがある場合があります。**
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

**3. 2 台目のノード（ワーカーノード）からリソースをマウントしてテストします。クライアントソフトウェアをインストールすることから始めます。**  
<br>

**ワーカーノードで実施**
```
student@worker: ̃$ sudo apt-get -y install nfs-common nfs-kernel-server


<output_omitted>
```

**4. テストでは、2 番目のノードから showmount を使用してエクスポートされたディレクトリを確認することができます。cpノードのエイリアス名 k8scp を使います。(/etc/hostsを参照してください)**
```
student@worker: ̃$ showmount -e k8scp   #<-- cpノードのエイリアス


Export list for k8scp:
/opt/sfw *
```

**5. ディレクトリをマウントします。/etc/fstabを編集しない限り、永続的なマウントにはならないことに注意してください。指定するノード名は cp ノードの名前に変更してください。**
```
student@worker: ̃$ sudo mount k8scp:/opt/sfw /mnt
```

**6. スクリプトで作成されたhello.txtファイルが表示できることを確認します。**
```
student@worker: ̃$ ls -l /mnt


total 4-rw-r--r-- 1 root root 9 Sep 28 17:55 hello.txt
```

**7. cp ノードに戻り、PersistentVolume の種類を持つオブジェクトの YAML ファイルを作成します。付属のサンプルファイルでは、server: パラメータを編集する必要があります。k8scp エイリアス名と、前のステップで作成したディレクトリを使用します。  
構文のみがチェックされるので、名前やディレクトリが正しくなくてもエラーにはなりませんが、間違ったリソースを使用した Podは起動しません。なお、accessModes は現在のところ実際のアクセスには影響しないので、通常は Label として使用します。**  
<br>
**注意）テキストではコントロールプレーンノード名を使用していますが、今回はエイリアス名を使います**
<br>
**コントロールプレーンノードで実施**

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

[PVol.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Labfiles/PVol.yaml)

**8. pvvol-1 という名前の新しい 1Gi ボリュームを作成し、確認します。ステータスがAvailable と表示されていることに注意してください。先ほど、イメージレジストリ用に 2 つの永続ボリュームを作成したことを思い出してください。**
```
student@cp: ̃$ kubectl create -f PVol.yaml


persistentvolume/pvvol-1 created
```
```
student@cp: ̃$ kubectl get pv


NAME             CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASSREASON  AGE
pvvol-1          1Gi        RWX            Retain           Available                               4s
registryvm       200Mi      RWO            Retain           Bound       default/nginx-claim0        4d
task-pv-volume   200Mi      RWO            Retain           Bound       default/registry-claim0     4d
```

**9. 新しいボリュームができたので、それを Pod で使用するために PersistentVolumeClaim (pvc) を使用します。ローカルレジストリから 2 つの既存の要求があるはずです。**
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

[pvc.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Labfiles/pvc.yaml)

**11. 新しい pvc を作成し、ステータスがbound であることを確認します。200Mi が提案されたにもかかわらず、サイズが1Gi であることに注意してください。少なくともそのサイズのボリュームしか使用できないため、少なくとも指定したサイズのスペースがある最初のボリュームが選択されました。**
```
student@cp: ̃$ kubectl create -f pvc.yaml


persistentvolumeclaim/pvc-onecreated
```
```
student@cp: ̃$ kubectl get pvc


NAME              STATUS    VOLUME           CAPACITY   ACCESS MODES   STORAGECLASS   AGE
nginx-claim0      Bound     registryvm       200Mi      RWO                           4d
pvc-one           Bound     pvvol-1          1Gi        RWX                           4s
registry-claim0   Bound     task-pv-volume   200Mi      RWO                           4d
```

**12. 次に、物理ボリュームのステータスを見ます。bound と表示されるはずです。**
```
student@cp: ̃$ kubectl get pv


NAME           CAPACITY ACCESS MODES RECLAIM POLICY STATUSCLAIM      STORAGECLASS   REASON    AGE
pvvol-1        1Gi      RWX          Retain         Bounddefault/pvc-one                      14m
registryvm     200Mi    RWO          Retain         Bounddefault/nginx-claim0                 4d
task-pv-volume 200Mi    RWO          Retain         Bounddefault/registry-claim0              4d
```

**13. simpleapp.yaml ファイルを編集して、2 つの新しいセクションを追加します。1 つはボリュームマウントポイントを使用するコンテナのためのセクションで、既にcar-vol というエントリがあるはずです。もう 1 つのセクションは、Deployment 全般にボリュームを追加するもので、configMap ボリュームセクションの後に置くことができます。**
```
student@cp: ̃$ vim $HOME/app1/simpleapp.yaml
```

![Chap5-8](/uploads/aa5ebae2ab2fae35d8f1eb767343e8cc/Chap5-8.png)

[simpleapp.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Labfiles/simpleapp-5.yaml)

**14. Deployment を削除して再作成します。**
```
student@cp: ̃$ kubectl delete deployment try1 ; kubectl create -f $HOME/app1/simpleapp.yaml


deployment.apps "try1" deleted
deployment.apps/try1 created
```

**15. Deployment 内のいずれかの Pod の詳細を表示すると、/opt以下にマウントされたnfs-vol が表示されるはずです。Pod 名を使用する場合は、タブキーによるコマンドライン補完を使用すると便利です。**
```
student@cp: ̃$ kubectl describe pod try1-594fbb5fc7-5k7sj


<output_omitted>
    Mounts:/etc/cars from car-vol (rw)
      /opt from nfs-vol (rw)
      /var/run/secrets/kubernetes.io/serviceaccount from  default-token-j7cqd (ro)
<output_omitted
```


<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Lab5-3.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)
