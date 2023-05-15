## 持続時間のあるアプリケーションを設計する。ジョブの作成

ほとんどのアプリケーションは常に利用できるようにデプロイされますが、中には特定の回数だけ実行するジョブや、定期的に実行するクロンジョブというものもあります。

**1. 3秒間スリープして停止するコンテナを実行するジョブを作成します**

```
student@cp:〜$ vim job.yaml
```
![Chap4-1](/uploads/003c510567acc883a12ac1ed9b311213/Chap4-1.png)

[job.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter4/Labfiles/job.yaml)


**2. ジョブを作成し、ベリファイして詳細を表示します。この例では、ジョブを3秒後にチェックし、完了後に再度チェックすることを示しています。入力の速さによって、異なる出力が表示される場合があります。**

```
student@cp:〜$ kubectl create -f job.yaml


job.batch/sleepy created
```
```
student@cp: ̃$ kubectl get job


NAME     COMPLETIONS   DURATION   AGEsleepy   0/1           3s         3s
```
```
student@cp: ̃$ kubectl describe jobs.batch sleepy


Name:           sleepyNamespace:      defaultSelector:       controller-uid=24c91245-d0fb-11e8-947a-42010a800002Labels:         controller-uid=24c91245-d0fb-11e8-947a-42010a800002job-name=sleepyAnnotations:    <none>Parallelism:    1Completions:    1Start Time:     Sun, 03 Nov 2019  04:22:50 +0000Completed At:   Sun, 03 Nov 2019  04:22:55 +0000Duration:       5sPods Statuses:  0 Running / 1 Succeeded / 0 Failed<output_omitted>V2023-02-28© Copyright the Linux Foundation 2023. All rights reserved.

```
```
student@cp: ̃$ kubectl get job


NAME     COMPLETIONS   DURATION   AGEsleepy   1/1           5s         17s
```

**3. ジョブの設定情報を表示します。ジョブの実行方法に影響を与えるために使用できる3つのパラメーターがあります。使用する
-o yamlでこれらのパラメータを見ることができます。backoffLimit、completion、そしてparallelismが確認できます。次にこれらのパラメータを追加します。**

```
student@cp: ̃$ kubectl get jobs.batch sleepy -o yaml


<output_omitted>uid: c2c3a80d-d0fc-11e8-947a-42010a800002spec:backoffLimit: 6completions: 1parallelism: 1selector:matchLabels:<output_omitted>
```

**4. 完了状態でAGEし続けるので、ジョブを削除する。**
```
student@cp: ̃$ kubectl delete jobs.batch sleepy


job.batch "sleepy" deleted
```

**5. YAMLを編集し、completions:パラメータを追加して5とする。**
```
student@cp: ̃$ vim job.yaml
```

![Chap4-2](/uploads/6b855e9009760b0f61ffa04a40fdf4ff/Chap4-2.png)

[job.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter4/Labfiles/job-2.yaml)

**6. ジョブを再度作成します。ジョブを表示すると、COMPLETIONSが5つのうち0から始まっていることに注意してください。**
```
student@cp: ̃$ kubectl create -f job.yaml


job.batch/sleepy created
```
```
student@cp: ̃$ kubectl get jobs.batch


NAME     COMPLETIONS   DURATION   AGEsleepy   0/5          5s         5s

```

**7. 走っているポッドを表示します。ここでも、タイピングの速度によって出力が異なる場合があります。**
```
student@cp: ̃$ kubectl get pods


NAME                        READY   STATUS           RESTARTS   
AGEnginx-67f8fb575f-g4468      1/1     Running          2          
2dregistry-56cffc98d6-xlhhf   1/1     Running          1          
2dsleepy-z5tnh                0/1     Completed        0          8ssleepy-zd692                1/1     Running          0          3s<output_omitted>
```

**8. 最終的にすべてのジョブが完了します。検証後、ジョブを削除してください。**
```
student@cp: ̃$ kubectl get jobs


NAMECOMPLETIONS   DURATION   AGE
sleepy   5/526s        10m
```
```
student@cp: ̃$kubectl delete jobs.batch sleepy


job.batch "sleepy" deleted
```

**9. YAMLをもう一度編集します。今回はparallelism: パラメータを追加します。一度に2つのポッドがデプロイされるように、2 に設定します。**

![Chap4-3](/uploads/bd7512dc10bf223ff1b89b5df1081ccb/Chap4-3.png)
[job.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter4/Labfiles/job-3.yaml)

**10. ジョブを再度作成します。5つすべてが完了するまで、ポッドが2つずつデプロイされるのが見えるはずです。**
```
student@cp: ̃$ kubectl create -f job.yaml
```
```
student@cp: ̃$ kubectl get pods


NAME                        READY   STATUS    RESTARTS   
AGEnginx-67f8fb575f-g4468      1/1     Running   
2dregistry-56cffc98d6-xlhhf   1/1     Running   1          
2dsleepy-8xwpc                1/1     Running   0          
5ssleepy-xjqnf                1/1     Running   0          
5stry1-c9cb54f5d-b45gl        2/2     Running   0          
8h
<output_omitted>
```
```
student@cp: ̃$ kubectl get jobs


NAME     COMPLETIONS   DURATION   AGE
sleepy   3/5           11s        11s
```

**11. 一定秒数後にジョブを停止させるパラメータを追加します。activeDeadlineSeconds:を15に設定します。15秒間実行されると、ジョブとすべてのポッドが終了します。**
```
student@cp: ̃$ vim job.yaml

```
![Chap4-4](/uploads/93e0277114268696d500e0a453db8792/Chap4-4.png)

[job.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter4/Labfiles/job-4.yaml)


**12. ジョブを削除し、再度作成します。4回実行された後、それ以上完了することなくエージングが継続されるはずです。**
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

**13. オブジェクトのYAML出力のStatusセクションにあるmessage: エントリを表示します。ジョブがまだ実行されていない場合、より少ないステータスが表示されるかもしれません。もしそうなら、待ってもう一度試してみてください。**
```
student@cp: ̃$ kubectl get job sleepy -o yaml


<output_omitted>
status:conditions:- 
lastProbeTime: "2019-11-03T16:06:10Z"
lastTransitionTime: "2019-11-03T16:06:10Z"
message: Job was active longer than specified 
deadlinereason: 
DeadlineExceededstatus: "True"type: 
Failedfailed: 1
startTime: "2019-11-03T16:05:55Z"
succeeded: 4

```

**14. ジョブを削除します。**
```
student@cp: ̃$ kubectl delete jobs.batch sleepy


job.batch "sleepy" deleted
```

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/edit/main/Chapter4/Lab4-3.md)





