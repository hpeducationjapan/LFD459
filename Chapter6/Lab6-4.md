# 課題6.4: NetworkPolicyの実装

Kubernetesの初期のアーキテクチャの決定として、すべてのPodが他のすべてのPodやノードに接続できるように設計された非分離型がありました。最近のリリースでは、NetworkPolicyを使用することでPodを分離することができます。このポリシーは、Project Calicoのようなネットワークプラグインがポリシーに従うことができる場合にのみ効果を発揮します。flannel のようなプラグインで使用した場合、ポリシーは何の効果もありません。matchLabels を使用すると、namespaceSelector を使用して選択できる名前空間内をより細かく選択することができます。複数のラベルを使用することで、複雑なルールを適用することができます。詳しくは、https://kubernetes.io/docs/concepts/services-networking/network-policies をご覧ください。

**1. すべてのトラフィックを拒否するデフォルトポリシーを作成することから始めます。クラスタに取り込まれると、他のポリシーで選択されていないすべてのポッドに影響し、ほとんど閉じた環境を作り出します。イングレスまたはエグレスのトラフィックのみを拒否したい場合は、他のpolicyTypeを削除することができます。**
```
student@cp: ̃$ cd $HOME/app2/
```
```
student@cp: ̃/app2$ vim allclosed.yaml
```

![Chap6-9](/uploads/8f51ae3d5cc5fdc7341b56ccd3d28c80/Chap6-9.png)

[allclosed.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/allclosed.yaml)


**2. 新しいネットワークポリシーをテストする前に、このポリシーが適用されていない状態でネットワークアクセスが機能することを確認する必要があります。secondappをアップデートして、nginxが動作する新しいコンテナを追加し、アクセスをテストしてください。まず、以下のように、nginxイメージとWebサーバ名の2行を追加します。ポッドが終了するまでに少し時間がかかるので、ファイルを削除してから編集することにします。**
```
student@cp: ̃/app2$ kubectl delete pod secondapp


pod "secondapp" deleted
```
```
student@cp: ̃/app2$ vim second.yaml
```

![Chap6-10](/uploads/6a0101730d80f3e37f6e38243b43f5fb/Chap6-10.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/second-5.yaml)

**3. 新しいPodを作成します。コンテナは1つしか起動しないので、ポッドはContainerCreatingからError、CrashLoopBackOffに移行することに注意してください。次のステップでエラーのトラブルシューティングを行います。**
```
student@cp: ̃/app2$ kubectl create -f second.yaml


pod/secondapp created
```
```
student@cp: ̃/app2$ kubectl get pods


NAME                       READY  STATUS            RESTARTS   AGE
nginx-6b58d9cdfd-9fnl4     1/1    Running           1          2d
Registry-795c6c8b8f-hl5wf  1/1    Running           2          2d
secondapp                  1/2    CrashLoopBackOff  1          13s
<output_omitted>
```

**4. 障害に至るまでの出来事を詳しく見てみましょう。イメージは引き出され、コンテナは開始されました。失敗したのは、コンテナの完全な実行でした。**
```
student@cp: ̃/app2$ kubectl get event


<output_omitted>
25s         Normal    Scheduled   Pod    Successfully assigned default/secondapp to cp
4s          Normal    Pulling     Pod    pulling image "nginx"
2s          Normal    Pulled      Pod    Successfully pulled image "nginx"
2s          Normal    Created     Pod    Created container
2s          Normal    Started     Pod    Started container
23s         Normal    Pulling     Pod    pulling image "busybox"
21s         Normal    Pulled      Pod    Successfully pulled image "busybox"
21s         Normal    Created     Pod    Created container
21s         Normal    Started     Pod    Started container
1s          Warning   BackOff     Pod    Back-off restarting failed container
```

**5. 前の出力で言及したウェブサーバーコンテナのログを表示します。userディレクティブとディレクトリを作成する権限がないことに関するエラーがあることに注意してください。**
```
student@cp: ̃/app2$ kubectl logs secondapp webserver
```
![Chap6-11](/uploads/46a275a051404758a38095de43fbc307/Chap6-11.png)

**6. ポッドを削除する。YAMLファイルを編集して、ポッド全体のUIDの設定をコメントアウトします。**
```
student@cp: ̃/app2$ kubectl delete -f second.yaml


pod "secondapp" deleted
```
```
student@cp: ̃/app2$ vim second.yaml
```
![Chap6-12](/uploads/b5cb3ae969e87ee35afb0150ebe949fb/Chap6-12.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/second-6.yaml)


**7. 再度Podを作成します。今度は両方のコンテナが実行されるはずです。入力の速さによっては、前のPodが完全に終了するのを待つ必要があるかもしれません。**
```
student@cp: ̃/app2$ kubectl create -f second.yaml


pod/secondapp created
```
```
student@cp: ̃/app2$ kubectl get pods


NAME                        READY     STATUS      RESTARTS   AGE
<output_omitted>
secondapp                   2/2       Running     0          5s
```


