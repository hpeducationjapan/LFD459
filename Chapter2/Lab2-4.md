# 課題2.4: マルチコンテナPod

1 つの Pod に 1 つのコンテナを使用することで、最もきめ細かく、デカップリングが可能になります。一方で 1 つの Pod に複数 のコンテナ(コンポジットコンテナと呼ばれることもある)をデプロイする理由もまだあります。セカンダリコンテナはプライマ リコンテナのログを処理したり強化したりするサイドカーコンセプトであったり、外部へのプロキシとして機能するアンバサ ダーコンセプト、外部フォーマットに合わせてデータを修正するアダプターコンセプトなどがその理由です。3 つのコンセプト はすべて、プライマリコンテナにはない機能を実行するためのセカンダリコンテナです。


<br>

**1. ロギングを処理するために、Pod に 2 つ目のコンテナを追加します。fluentd の使い方の詳細は省きますが、既存の Pod に独自のリポジトリからロギングコンテナを追加していきます。2 つ目のコンテナはサイドカーとして機能することになります。この
状態では、2 つ目のコンテナを追加して、それが実行されていることを確認するだけです。Deployment 設定の章では、この Podに対して作業を続け、永続的なストレージの追加、configMap を使って fluentd を設定します。
YAML ファイルを編集し、fluentd コンテナを追加します。追加するコンテナの前につけるダッシュ（-）は前のコンテナのダッシュと並ぶはずです。この時点で、2 つ目のコンテナを起動するには、名前とイメージで十分なはずです。**
```
student@cp:˜$ vim basic.yaml
```
![chap2-6](/uploads/f822bb8066e727c93f0e9d090dd7fff4/chap2-6.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Labfiles/basic-4.yaml)

<br>

**2. 削除して、再度 Pod を作成します。コマンドはセミコロンで区切って 1 行で打てます。今回はREADY の欄に2/2 と表示されているはずです。また、kubectl describe の出力内に fluentd コンテナの情報があるはずです。**
```
student@cp:˜$ kubectl delete pod basicpod ; kubectl create -f basic.yaml

pod "basicpod" deleted
pod/basicpod created
```
```
student@cp:˜$ kubectl get pod

NAME     READY STATUS  RESTARTS AGE
basicpod 2/2   Running 0        2m8s

```
```
student@cp:˜$ kubectl describe pod basicpod

Name: basicpod
Namespace: default
Priority: 0
Node: cp/10.128.0.11
....
fdlogger:
Container ID: docker://f0649457217f00175ce9aec35022d0b238b9b....
Image: fluent/fluentd
....

```

<br>

**3. とりあえず、ポッドをシャットダウンします。今後の演習で再び使用します。**
```
student@cp:˜$ kubectl delete pod basicpod

pod "basicpod" deleted
```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter2/Lab2-5.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

