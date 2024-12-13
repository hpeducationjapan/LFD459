# 課題4.3: 期間を考慮したアプリケーションの設計: CronJob の作成

CronJob は、時間が来たときにあなたの代わりにバッチ Job を作成する監視ループを作成します。ここでは、既存の Job ファイルを使用して開始することにします。


**1. Job ファイルを新規ファイルにコピーします。**
```
student@cp: ̃$ cp job.yaml cronjob.yaml

```

**2. 以下に示す注釈付きファイルのように編集してください。**
```
student@cp: ̃$ vim cronjob.yaml
```
![Chap4-5](/uploads/7227f2d5382deae51447b2cc6ac8b649/Chap4-5.png)

[cronjob.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Labfiles/cronjob.yaml)

**3. 新しいCronJob を作成します。Job を表示します。CronJob が実行され、新しいバッチJob が生成されるまで、2 分かかります。**
```
student@cp: ̃$ kubectl create -f cronjob.yaml

cronjob.batch/sleepy created
```
```
student@cp: ̃$ kubectl get cronjobs.batch

NAME     SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
sleepy   */2 * * * *   False     0        <none>          8s
```
```
student@cp: ̃$ kubectl get job

No resources found in default namespace.
```

**4. 2分後、ジョブの実行が開始されるのが確認できるはずです。**
```
student@cp: ̃$ kubectl get cronjobs.batch

NAME     SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
sleepy   */2 * * * *   False     0        21s             2m1s
```
```
student@cp: ̃$ kubectl get jobs.batch

NAME                COMPLETIONS   DURATION   AGE
sleepy-1539722040   1/1           5s         18s
```
```
student@cp: ̃$ kubectl get jobs.batch

NAME                COMPLETIONS   DURATION   AGE
sleepy-1539722040   1/1           5s         5m17s
sleepy-1539722160   1/1           6s         3m17s
sleepy-1539722280   1/1           6s         77s
```

**5. Job が10 秒以 上 継続すると終了するようにします。まず、sleep コマンドを 30 秒間実行するように編集し、activeDeadlineSeconds: エントリをコンテナに追加します。**
```
student@cp: ̃$ vim cronjob.yaml
```

![Chap4-6](/uploads/00d8787afb27252ffd4c579bf53e30ac/Chap4-6.png)

[cronjob.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Labfiles/cronjob-2.yaml)

**6. CronJob を削除して再作成します。タイマーにより、バッチJob の作成と終了に数分かかる場合があります。**
```
student@cp: ̃$ kubectl delete cronjobs.batch sleepy

cronjob.batch "sleepy" deleted
```
```
student@cp: ̃$ kubectl create -f cronjob.yaml

cronjob.batch/sleepy created
```
```
student@cp: ̃$ sleep 120 ; kubectl get jobs

NAME              STATUS   COMPLETIONS   DURATION   AGE
sleepy-28899476   Failed   0/1           84s        84s
```
```
student@cp: ̃$ kubectl get cronjobs.batch

NAME     SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
sleepy   */2 * * * *   False     1        72s             94s
```
```
student@cp: ̃$ kubectl get jobs

NAME                COMPLETIONS   DURATION   AGE
sleepy-1539723240   0/1           75s        75s
```
```
student@cp: ̃$ kubectl get jobs

NAME              STATUS    COMPLETIONS   DURATION   AGE
sleepy-28899478   Failed    0/1           2m1s       2m1s
sleepy-28899480   Running   0/1           1s         1s

※タイミングによって2つのjobを確認できますが、1つのみかもしれません。
```
```
student@cp: ̃$ kubectl get cronjobs.batch

NAME     SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
sleepy   */2 * * * *   False     0        31s             2m53s

※表示はタイミングにより異なるかもしれません。
```

**7. CronJobを削除してクリーンアップします。**
```
student@cp: ̃$  kubectl delete cronjobs.batch sleepy

cronjob.batch "sleepy" deleted
```

<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Lab4-4.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

