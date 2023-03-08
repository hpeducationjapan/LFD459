# 課題2.4: マルチコンテナポッド

1つのPodに1つのコンテナを使用することで、最もきめ細かく、デカップリングが可能になります。1つのPodに複数のコンテナ（コンポジットコンテナと呼ばれることもある）をデプロイする理由もまだあるようです。セカンダリーコンテナは、プライマリーのログを処理したり強化したりする、サイドカーコンセプト、外部へのプロキシとして機能する、アンバサダーコンセプト、アダプターなどの外部フォーマットに合わせてデータを修正する、などである。3つのコンセプトはすべて、プライマリコンテナにはない機能を実行するためのセカンダリコンテナです。

<br>

**1. ロギングを処理するために、Podに2つ目のコンテナを追加します。fluentdの使い方の詳細は省きますが、既存のPodに独自のリポジトリからロギングコンテナを追加していきます。2つ目のコンテナはサイドカーとして機能することになります。この状態では、2つ目のコンテナを追加して、それが実行されていることを確認するだけです。デプロイメント設定の章では、永続的なストレージを追加してこのポッドに作業を続け、configMap を使って fluentd を設定します。
YAMLファイルを編集し、fluentdコンテナを追加します。ダッシュは前のコンテナのダッシュと並ぶはずです。この時点では、名前とイメージで2つ目のコンテナを起動するのに十分なはずです。**
```
student@cp:˜$ vim basic.yaml
```
![chap2-6](/uploads/f822bb8066e727c93f0e9d090dd7fff4/chap2-6.png)

[basic.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter2/Labfiles/basic-4.yaml)

<br>

**2. 削除して、再度ポッドを作成します。コマンドはセミコロンで区切って1行で打てます。今回はREADYの欄に2/2と表示されているはずです。また、kubectl describeの出力内にfluentdコンテナの情報があるはずです。**
```
student@cp:˜$ kubectl delete pod basicpod ; kubectl create -f basic.yaml

pod "basicpod" deleted
pod/basicpod created

student@cp:˜$ kubectl get pod

NAME READY STATUS RESTARTS AGE
basicpod 2/2 Running 0 2m8s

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

**3. とりあえず、ポッドをシャットダウンします。将来の演習で再び使用します。**
```
student@cp:˜$ kubectl delete pod basicpod

pod "basicpod" deleted
```

以上

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter2/Lab2-5.md)



