# 課題4.4: Label の使用

Label を作成し、操作します。Deployment、ReplicaSet、Pod の Label の相互作用を理解しましょう。

**1. design2 という新しい Deployment を作成します。**
```
student@cp: ̃$ kubectl create deployment design2 --image=nginx

deployment.apps/design2created
```

**2. design2Deployment のワイドな kubectl get 出力を表示し、SELECTOR をメモしておきます。**
```
student@cp: ̃$ kubectl get deployments.apps design2 -o wide

NAMEREADY  UP-TO-DATE  AVAILABLE  AGE     CONTAINERS  IMAGES  SELECTOR
design2    1/1         1          12m13s  nginx       nginx   app=design2
```

**3. -l オプションを使用すると、セレクタを使用して Deployment 内で実行されている Pod を一覧表示します。実行中の Pod は 1 つだけのはずです。**
```
student@cp: ̃$ kubectl get -l app=design2 pod

NAME                       READY   STATUS    RESTARTS   AGE
design2-766d48574f-5w274   1/1     Running   0          3m1s
```

**4. Deployment のセレクタを使用して、Pod の詳細を YAML 形式で表示します。今回は –selector オプションを使用します。出力される Pod の Label を探します。Deployment のものと一致するはずです。**
```
student@cp: ̃$ kubectl get --selector app=design2 pod  -o yaml

apiVersion: v1
kind: Pod
metadata:
  annotations:
    cni.projectcalico.org/podIP: 192.168.113.222/32
  creationTimestamp: "2020-01-31T16:29:37Z"
  generateName: design2-766d48574f-
  labels:
    app: design2
    pod-template-hash: 766d48574f
....
```

**5. ポッドラベルを好きな値（色）に編集してください。**
```
student@cp: ̃$ kubectl edit pod design2-766d48574f-5w274
```
![Chap4-7](/uploads/7f4466cf5aa473f4e6b58dbdc053bf6a/Chap4-7.png)

**6. 次に、Deployment に含まれる Pod の数を表示します。次に、名前に design2 が含まれているものがいくつあるか確認します。Pod の AGE を確認してください。**
```
student@cp: ̃$ kubectl get deployments.apps design2 -o wide

NAME     READY  UP-TO-DATE  AVAILABLE  AGE  CONTAINERS  IMAGES  SELECTOR
design2  1/1    1           1          56s  nginx       nginx   app=design2
```
```
student@cp: ̃$ kubectl get pods | grep design2

design2-766d48574f-5w274   1/1     Running            0          82s
design2-766d48574f-xttgg   1/1     Running            0          2m12s
```
**7. design2のDeploymentを削除します。**
```
student@cp: ̃$ kubectl delete deploy design2

deployment.apps "design2" deleted
```

**8. 名前にdesign2 が含まれる Pod をもう一度確認します。最初に Deployment を作成したときのAGE を持つ Pod が 1 つ見つかるはずです。Label が編集されると、（Deploymentは管理対象では無いと判断して）ステータスが仕様と一致し、意図した Label で動作するレプリカ（Pod）が存在するように、Deployment は新しい Pod を作成します。**
```
student@cp: ̃$ kubectl get pods | grep design2

design2-766d48574f-5w274  1/1    Running           0         38m
```

**9. 前の手順で好きな色に編集したラベルと-lを使ってPodを削除します。コマンドの詳細は省略されています。前のステップでこれらのコマンドを把握しておいてください。**

<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Lab4-5.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)


