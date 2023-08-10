# 課題4.4: Label の使用

Label を作成し、操作します。Deployment、ReplicaSet、Pod の Label の相互作用を理解しましょう。

**1. design2という新しいデプロイメントを作成する**
```
student@cp: ̃$ kubectl create deployment design2 --image=nginx


deployment.apps/design2created
```

**2. design2デプロイのワイドなkubectl get出力を表示し、SELECTORをメモしておきます。**
```
student@cp: ̃$ kubectl get deployments.apps design2 -o wide


NAMEREADY  UP-TO-DATE  AVAILABLE  AGE    CONTAINERS  IMAGES  SELECTOR
design2  1/1    112m13s  nginx       nginx   app=design2
```

**3. lオプションを使用すると、セレクタを使用してデプロイメント内で実行されているポッドを一覧表示します。実行中のポッドは1つだけであるべきです。**
```
student@cp: ̃$ kubectl get -l app=design2 pod


NAMEREADY   STATUS    RESTARTS   AGE
design2-766d48574f-5w274   1/1     Running   03m1s
```

**4. デプロイメントセレクタを使用して、ポッドの詳細をYAML形式で表示します。今回は -selector オプションを使用します。出力されるポッドラベルを探します。デプロイメントのものと一致するはずです。**
```
student@cp: ̃$ kubectl get --selector app=design2 pod  -o yaml


apiVersion: v1
kind: Pod
metadata:
annotations:cni.projectcalico.org/podIP: 192.168.113.222/32
creationTimestamp: "2020-01-31T16:29:37Z"
generateName: design2-766d48574f-
labels:app: design2pod-
template-hash: 766d48574f....
```

**5. ポッドラベルを好きな色に編集してください。**
```
student@cp: ̃$ kubectl edit pod design2-766d48574f-5w274
```
![Chap4-7](/uploads/7f4466cf5aa473f4e6b58dbdc053bf6a/Chap4-7.png)

**6. 次に、デプロイメントに含まれるポッドの数を表示します。次に、名前にdesign2が含まれているものがいくつあるか確認します。Podの年齢を確認してください。**
```
student@cp: ̃$ kubectl get deployments.apps design2 -o wide


NAME     READY  UP-TO-DATE  AVAILABLE  AGE  CONTAINERS  IMAGES  SELECTOR
design2  1/1    1           1          56s  nginx       nginx   app=design2
```
```
student@cp: ̃$ kubectl get pods | grep design2


design2-766d48574f-5w274   1/1     Running            0          82sdesign2-766d48574f-xttgg   1/1     Running            0          2m12s
```
**7. design2のデプロイメントを削除します。**
```
student@cp: ̃$ kubectl delete deploy design2


deployment.apps "design2" deleted
```

**8. 名前にdesign2が含まれるPodをもう一度確認します。最初にデプロイメントを作成したときの年齢を持つポッドが 1 つ見つかるはずです。ラベルが編集されると、ステータスが仕様と一致し、意図したラベルで動作するレプリカが存在するように、デプロイは新しいポッドを作成します。**
```
student@cp: ̃$ kubectl get pods | grep design2


design2-766d48574f-5w274  1/1    Running           0         38m
```

**9. 前の手順で好きな色に編集したラベルと-lを使ってPodを削除します。コマンドの詳細は省略されています。前のステップでこれらのコマンドを把握しておいてください。**

<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter4/Lab4-5.md)


