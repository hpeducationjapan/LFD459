# 課題5.4: ローリングアップデートとロールバック

Podman を使ってsimpleapp のイメージを作成したので、コンテナの更新を行います。docker を使用している場合は、コマンドの構文が同じであることを忘れないでください。


**1. ソースを少し変更して、新しいイメージを作成します。このアプリケーションでは、アップデートとロールバックを使用します。最後の行にコメントを追加して、新しいイメージとして生成します。**
```
student@cp: ̃$ cd $HOME/app1
```
```
student@cp: ̃/app1$ vim simple.py
```
![Chap5-14](/uploads/659c535940e676791283df8765d365f5/Chap5-14.png)

[simple.py](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Labfiles/simple.txt)
<br>
テキストが開きますがそのまま使って下さい。  
<br>

**2. 現在のイメージ、タグ、どれくらい前に作成されたかを表示します。**
```
student@cp: ̃/app1$ sudo podman images |grep simple

10.97.177.111:5000/simpleapp latest    fd6e141c3a2e  14 hours ago   925 MB
localhost/simpleapp          latest    fd6e141c3a2e  14 hours ago   925 MB
```

**3. 再度イメージを構築します。新しいコンテナとイメージが作成されます。成功したらベリファイを行います。ローカルイメージには、異なるイメージ ID と最新の作成時刻があるはずです。**
```
student@cp: ̃/app1$ sudo podman build -t simpleapp .

STEP 1: FROM python:2
STEP 2: ADD simple.py /
--> c1620c253cb
STEP 3: CMD [ "python", "./simple.py" ]
STEP 4: COMMIT simpleapp
-->fd46f4115ebfd46f4115ebc87a064c15c57b08779b02deec97ab1abe92713689342ece496bd
```
```
student@cp: ̃/app1$ sudo podman images | grep simple

localhost/simpleapp                  latest    fd46f4115ebc  43 seconds ago  925 MB
10.97.177.111:5000/simpleapp         latest    fd6e141c3a2e  14 hours ago    925 MB
```

**4. 更新されたイメージにタグを付け、ローカルにホストされているレジストリにプッシュします。今回はイメージ名の末尾にv2 というタグを使用します。**
```
student@cp: ̃/app1$ sudo podman tag simpleapp $repo/simpleapp:v2
```
```
student@cp: ̃/app1$ sudo podman push $repo/simpleapp:v2

Getting image source signatures
Copying blob 46829331b1e4 skipped: already exists
Copying blob 47458fb45d99 skipped: already exists
Copying blob 461719022993 skipped: already exists
Copying blob a3c1026c6bcc skipped: already exists
Copying blob d35c5bda4793 skipped: already exists
Copying blob f1d420c2af1a skipped: already exists
Copying blob bbcb11d3fa81 done
Copying blob ceee8816bb96 skipped: already exists
Copying blob da7b0a80a4f2 skipped: already exists
Copying blob e571d2d3c73c skipped: already exists
Copying config fd46f4115e doneWriting manifest to image destinationStoring signatures
```

**5. もう一度イメージを確認してください。同じイメージ ID で、v2 のタグが付いたエントリーが追加されているはずです。**
```
student@cp: ̃/app1$ sudo podman images |grep simple

10.97.177.111:5000/simpleapp         v2        fd46f4115ebc  3 minutes ago  925 MB
localhost/simpleapp                  latest    fd46f4115ebc  3 minutes ago  925 MB
10.97.177.111:5000/simpleapp         latest    fd6e141c3a2e  14 hours ago   925 MB
```

**6. ワーカーノード上で動作するターミナルに接続します。バージョンを尋ねずにイメージをPullします。これは、最新のイメージをPullし、次にv2をPullすると予想されます。デフォルトでは新しいバージョンのイメージをPullしなかったことに注意してください。文字通り、最新のタグは最新のイメージと何の関係もありません。**　　

<br>

**ワーカーノードで実施**

```
student@worker: ̃$ sudo podman pull $repo/simpleapp

Trying to pull 10.97.177.111:5000/simpleapp:latest...
Getting image source signatures
Copying blob ca488b1eb9fa skipped: already exists
Copying blob 1f22e54987ac skipped: already exists
Copying blob 33be93024b52 skipped: already exists
Copying blob 41b428188c3d skipped: already exists
Copying blob 6dae3f0239bb skipped: already exists
Copying blob 637977187da0 skipped: already exists
Copying blob 3263dd1bdf84 [--------------------------------------] 0.0b / 0.0b
Copying blob 7506b856c5df [--------------------------------------] 0.0b / 0.0b
Copying blob 19aa3a14ed80 [--------------------------------------] 0.0b / 0.0b
Copying blob c45f0d38c649 [--------------------------------------] 0.0b / 0.0b
Copying config fd6e141c3a doneWriting manifest to image destination
Storing signatures
fd6e141c3a2e2d663f56c0fa7a4d056f73f6d1f63da6e36b19d7ef006dd8fff6
```
```
student@worker: ̃$ sudo podman pull $repo/simpleapp:v2

Trying to pull 10.97.177.111:5000/simpleapp:v2...
Getting image source signatures
Copying blob ca488b1eb9fa skipped: already exists
Copying blob 1f22e54987ac skipped: already exists
Copying blob 6dae3f0239bb skipped: already exists
Copying blob 41b428188c3d skipped: already exists
Copying blob 637977187da0 skipped: already exists
Copying blob 33be93024b52 skipped: already exists
Copying blob 3263dd1bdf84 skipped: already exists
Copying blob 7506b856c5df skipped: already exists
Copying blob c45f0d38c649 skipped: already exists
Copying blob 4da1215fbbb8 done
Copying config fd46f4115e done
Writing manifest to image destination
Storing signatures
fd46f4115ebc87a064c15c57b08779b02deec97ab1abe92713689342ece496bd
```

**7. cp ノードに戻り、kubectl edit を使用して try1 Deployment のイメージを更新し、v2 を使用するようにします。パラメータは 1つしか変更しないので、kubectl set コマンドを使用することもできます。設定ファイルは更新されていないため、削除や置換コマンドを実行しても新しいバージョンは含まれないことに注意してください。Pod の削除と再作成を順番に行うため、最大で 1分ほどかかることがあります。**
<br>

**コントロールプレーンノードで実施**
```
student@cp: ̃/app1$ kubectl edit deployment try1
```

![Chap5-15](/uploads/37c1e4c36ce7b580429f2663b0d3ae48/Chap5-15.png)

**※editでエラーになる時は行頭のインデントがずれていないか確認してください。**  

<br>

**8. 各 Pod が再作成され、新しいバージョンのイメージが使用されていることを確認します。古い ReplicaSet のスケールダウンを示すメッセージもあれば、新しいイメージを使用したスケールアップを示すメッセージもあることに注意してください。**
```
student@cp: ̃/app1$ kubectl get events

42mNormal    ScalingReplicaSet   Deployment   Scaled up replica set try1-7fdbb5d557 to 6
32s         Normal    ScalingReplicaSet   Deployment   Scaled up replica set try1-7fd7459fc6 to 2
32s         Normal    ScalingReplicaSet   Deployment   Scaled down replica set try1-7fdbb5d557 to5
32s         Normal    ScalingReplicaSet   Deployment   Scaled up replica set try1-7fd7459fc6 to 3
23s         Normal    ScalingReplicaSet   Deployment   Scaled down replica set try1-7fdbb5d557 to4
23s         Normal    ScalingReplicaSet   Deployment   Scaled up replica set try1-7fd7459fc6 to 4
22s         Normal    ScalingReplicaSet   Deployment   Scaled down replica set try1-7fdbb5d557 to3
22s         Normal    ScalingReplicaSet   Deployment   Scaled up replica set try1-7fd7459fc6 to 5
18s         Normal    ScalingReplicaSet   Deployment   Scaled down replica set try1-7fdbb5d557 to2
18s         Normal    ScalingReplicaSet   Deployment   Scaled up replica set try1-7fd7459fc6 to 6
8sNormal    ScalingReplicaSet   Deployment   (combined from similar events):Scaled down replica set try1-7fdbb5d557 to 0
```

**9. Deployment 内の Pod のイメージを表示します。イメージの表示だけに出力を絞ります。goproxy は変更されていないままですが、simpleapp はv2 になっているはずです。**
```
student@cp: ̃/app1$ kubectl describe pod try1-895fccfb-ttqdn |grep Image

Image:          10.105.119.236:5000/simpleapp:v2
Image ID:       10.97.177.111:5000/simpleapp@sha256:c3848fd3b5cdf5f241ceb4aa7e96c5c2be9f09f23eea1afe946f8507f3fcbc29
Image:          registry.k8s.io/goproxy:0.1
Image ID:       docker.io/library/goproxy@sha256:5334c7ad43048e3538775cb09aaf184f5e8cc8f1d93c209865c8f1d93c2098
```

**10. Deployment の更新履歴を表示します。**
```
student@cp: ̃/app1$ kubectl rollout history deployment try1

deployment.apps/try
1REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

**11. rollout history の出力で 2 つのリビジョンを比較します。イメージや Label は異なっているはずで、イメージの v2 が私たちが行った変更です。**
```
student@cp: ̃/app1$ kubectl rollout history deployment try1 --revision=1 > one.out
```
```
student@cp: ̃/app1$ kubectl rollout history deployment try1 --revision=2 > two.out
```
```
student@cp: ̃/app1:$ diff one.out two.out

1c1
< deployment.apps/try1 with revision #1
---
> deployment.apps/try1 with revision #2
4c4
<           pod-template-hash=1509661973
---
>           pod-template-hash=45197796
7c7
<     Image:        10.105.119.236:5000/simpleapp
---
>     Image:        10.105.119.236:5000/simpleapp:v2
```

**12. ロールアウトで元に戻す際に、–dry-run オプションを使用して元に戻される内容を表示します。これにより、新しいテンプレートを使用する前に確認することができます。**
```
student@cp: ̃/app1$ kubectl rollout undo --dry-run=client deployment/try1

deployment.apps/try1 Pod Template:
  Labels:        app=try1
  pod-template-hash=754bf9c75b
  Containers:
    simpleapp:
    Image:        10.97.177.111:5000/simpleapp
    Port:        <none>
    Host Port:        <none>
<output_omitted>
```

**13. Pod を表示します。入力の速さにもよりますが、try1 Pod は約 2 分前のものであるはずです。**
```
student@cp: ̃/app1$ kubectl get pods

NAME                        READY     STATUS    RESTARTS   AGE
nginx-6b58d9cdfd-9fnl4      1/1       Running   1          5d
registry-795c6c8b8f-hl5wf   1/1       Running   2          5d
try1-594fbb5fc7-7dl7c       2/2       Running   0          2m
try1-594fbb5fc7-8mxlb       2/2       Running   0          2m
try1-594fbb5fc7-jr7h7       2/2       Running   0          2m
try1-594fbb5fc7-s24wt       2/2       Running   0          2m
try1-594fbb5fc7-xfffg       2/2       Running   0          2m
try1-594fbb5fc7-zfmz8       2/2       Running   0          2m
```
**14. 今回はリビジョンは 2 つだけで、それもデフォルトで保持されています。もっとあれば、特定のバージョンを選択することができます。次のコマンドは、前のコマンドで–dry-run オプションがない場合と同じ効果を発揮します。（実際にロールバックします）**
```
student@cp: ̃/app1$ kubectl rollout undo deployment try1 --to-revision=1

deployment.apps/try1 rolled back
```

**15. Pod が終了して再作成されるまで、少し時間がかかることがあります。すべての Pod が再稼働するまで、チェックを続けてください。**
```
student@cp: ̃/app1$ kubectl get pods

NAME                        READY     STATUS        RESTARTS   AGE
nginx-6b58d9cdfd-9fnl4      1/1       Running       1          5d
registry-795c6c8b8f-hl5wf   1/1       Running       2          5d
try1-594fbb5fc7-7dl7c       2/2       Terminating   0          3m
try1-594fbb5fc7-8mxlb       0/2       Terminating   0          2m
try1-594fbb5fc7-jr7h7       2/2       Terminating   0          3m
try1-594fbb5fc7-s24wt       2/2       Terminating   02m
try1-594fbb5fc7-xfffg       2/2       Terminating   03m
try1-594fbb5fc7-zfmz8       1/2       Terminating   02m
try1-895fccfb-8dn4b         2/2       Running       022s
try1-895fccfb-kz72j         2/2       Running       010s
try1-895fccfb-rxxtw         2/2       Running       024s
try1-895fccfb-srwq4         1/2       Running       011s
try1-895fccfb-vkvmb         2/2       Running       031s
try1-895fccfb-z46qr         2/2       Running       031s
```

<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter5/Lab5-5.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

