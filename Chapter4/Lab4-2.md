## 課題 4.2: 期間を考慮したアプリケーションの設計: Job の作成

ほとんどのアプリケーションは常に利用できるようにデプロイされますが、中には特定の回数だけ実行するJob や、定期的に実行する CronJob というものもあります。

**0. ホームディレクトリでない場合は戻っておきます**
```
student@cp:〜/app1$ cd $HOME
```
**1. 3秒間スリープして停止するコンテナを実行するジョブを作成します**

```
student@cp:〜$ vim job.yaml
```
![Chap4-1](/uploads/003c510567acc883a12ac1ed9b311213/Chap4-1.png)

[job.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Labfiles/job.yaml)


**2. Job を作成し、ベリファイして詳細を表示します。この例では、Job を 3 秒後にチェックし、完了後に再度チェックすることを示しています。入力の速さによって、異なる出力が表示される場合があります。**

```
student@cp:〜$ kubectl create -f job.yaml

job.batch/sleepy created
```
```
student@cp: ̃$ kubectl get job

NAME     COMPLETIONS   DURATION   AGE
sleepy   0/1           3s         3s
```
```
student@cp: ̃$ kubectl describe jobs.batch sleepy

Name:           sleepy
Namespace:      default
Selector:       controller-uid=24c91245-d0fb-11e8-947a-42010a800002
Labels:         controller-uid=24c91245-d0fb-11e8-947a-42010a800002
job-name=sleepyAnnotations:    <none>
Parallelism:    1
Completions:    1
Start Time:     Sun, 03 Nov 2019  04:22:50 +0000
Completed At:   Sun, 03 Nov 2019  04:22:55 +0000
Duration:       5s
Pods Statuses:  0 Running / 1 Succeeded / 0 Failed
<output_omitted>
```
```
student@cp: ̃$ kubectl get job

NAME     COMPLETIONS   DURATION   AGE
sleepy   1/1           5s         17s
```

**3. Job の設定情報を表示します。Job の実行方法に影響を与えるために使用できる 3 つのパラメーターがあります。-o yaml を使用してこれらのパラメータを見ることができます。backoffLimit、completions、そしてparallelism が確認できます。次にこれらのパラメータを追加します。**

```
student@cp: ̃$ kubectl get jobs.batch sleepy -o yaml

<output_omitted>
  uid: c2c3a80d-d0fc-11e8-947a-42010a800002
spec:
  backoffLimit: 6
  completions: 1
  parallelism: 1
  selector:
    matchLabels:
<output_omitted>
```

**4. Job は完了状態のままで残り、AGE が増え続けるので、Job を削除します。**
```
student@cp: ̃$ kubectl delete jobs.batch sleepy

job.batch "sleepy" deleted
```

**5. YAML を編集し、completions: パラメータを追加して5 とします。**
```
student@cp: ̃$ vim job.yaml
```

![Chap4-2](/uploads/6b855e9009760b0f61ffa04a40fdf4ff/Chap4-2.png)

[job.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Labfiles/job-2.yaml)

**6. Job を再度作成します。Job を表示すると、COMPLETIONS が 5つのうち 0 から始まっていることに注意してください。**
```
student@cp: ̃$ kubectl create -f job.yaml

job.batch/sleepy created
```
```
student@cp: ̃$ kubectl get jobs.batch

NAME     COMPLETIONS   DURATION   AGE
sleepy   0/5           5s         5s

```

**7. 実行中の Pod を表示します。ここでも、タイピングの速度によって出力が異なる場合があります。**
```
student@cp: ̃$ kubectl get pods

NAME                        READY   STATUS           RESTARTS   AGE
nginx-67f8fb575f-g4468      1/1     Running          2          2d
registry-56cffc98d6-xlhhf   1/1     Running          1          2d
sleepy-z5tnh                0/1     Completed        0          8s
sleepy-zd692                1/1     Running          0          3s
<output_omitted>
```

**8. 最終的にすべての Job が完了します。検証後、Job を削除してください。**
```
student@cp: ̃$ kubectl get jobs

NAME     COMPLETIONS   DURATION   AGE
sleepy   5/5           26s        10m
```
```
student@cp: ̃$ kubectl delete jobs.batch sleepy

job.batch "sleepy" deleted
```

**9. YAMLをもう一度編集します。今回はparallelism: パラメータを追加します。一度に2つのポッドがデプロイされるように、2 に設定します。**
```
student@cp:〜$ vim job.yaml
```

![Chap4-3](/uploads/bd7512dc10bf223ff1b89b5df1081ccb/Chap4-3.png)

[job.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Labfiles/job-3.yaml)

**10. Job を再度作成します。5 つすべてが完了するまで、Pod が 2 つずつデプロイされるのが見えるはずです。**
```
student@cp: ̃$ kubectl create -f job.yaml
```
```
student@cp: ̃$ kubectl get pods

NAME                        READY   STATUS    RESTARTS   AGE
nginx-67f8fb575f-g4468      1/1     Running   0          2d
registry-56cffc98d6-xlhhf   1/1     Running   1          2d
sleepy-8xwpc                1/1     Running   0          5s
sleepy-xjqnf                1/1     Running   0          5s
try1-c9cb54f5d-b45gl        2/2     Running   0          8h
<output_omitted>
```
```
student@cp: ̃$ kubectl get jobs

NAME     COMPLETIONS   DURATION   AGE
sleepy   3/5           11s        11s
```

**11. 一定秒数後に Job を停止させるパラメータを追加します。activeDeadlineSeconds: を15 に設定します。15 秒間実行されると、Job とすべての Pod が終了します。**
```
student@cp: ̃$ vim job.yaml

```
![Chap4-4](/uploads/93e0277114268696d500e0a453db8792/Chap4-4.png)

[job.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Labfiles/job-4.yaml)


**12. Job を削除し、再度作成します。4 回（2回かもしれません）実行された後、それ以上完了することなくエージングが継続されるはずです。**
```
student@cp: ̃$ kubectl delete jobs.batch sleepy

job.batch "sleepy" deleted
```
```
student@cp: ̃$ kubectl create -f job.yaml

job.batch/sleepy created
```
```
student@cp: ̃$ kubectl get jobs

NAME     COMPLETIONS   DURATION   AGE
sleepy   2/5           6s         6s
```
```
student@cp: ̃$ kubectl get jobs

NAME     COMPLETIONS   DURATION   AGE
sleepy   4/5           16s        16s
```

**13. オブジェクトの YAML 出力のStatus セクションにある message: エントリを表示します。Job がまだ実行されていない場合、より少ないstatus が表示されるかもしれません。そうであれば、待ってもう一度試してみてください。**
```
student@cp: ̃$ kubectl get job sleepy -o yaml

<output_omitted>
status:
  conditions:
  - lastProbeTime: "2019-11-03T16:06:10Z"
    lastTransitionTime: "2019-11-03T16:06:10Z"
    message: Job was active longer than specified deadline
    reason: DeadlineExceeded
    status: "True"
    type: Failed
failed: 1
startTime: "2019-11-03T16:05:55Z"
succeeded: 4

```

**14. ジョブを削除します。**
```
student@cp: ̃$ kubectl delete jobs.batch sleepy

job.batch "sleepy" deleted
```

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Lab4-3.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

