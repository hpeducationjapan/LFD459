# 課題6.1: PodとコンテナのSecurityContextの設定

**セキュリティと連携する概要**  
このラボでは、simpleappのYAMLファイルが長くなって読みづらくなってきたので、新しいアプリケーションのセキュリティ機能を実装します。Kubernetesのアーキテクチャは、より小さく、分離され、一時的なアプリケーションが一緒に働くことを好む。私たちは、演習でそれを模倣し続けます。  
この演習では、2つの新しいアプリケーションを作成します。1つは、ホストノードへのアクセスを制限しますが、エンコードされたデータにアクセスできるようにします。もう1つは、ネットワークセキュリティポリシーを使用して、デフォルトの全アクセスのKubernetesポリシーから、ほとんど閉じたネットワークに移行する予定です。まず、ポッドとコンテナのセキュリティコンテキストを設定し、次にシークレットの作成と消費を行い、最後にネットワークセキュリティポリシーを設定する予定です。

**1. まず、2つ目のアプリケーションのために新しいディレクトリを作成します。そのディレクトリに移動します。**
```
student@cp: ̃$ kubectl get svc


NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGEkubernetes   ClusterIP   10.96.0.1        <none>        443/TCP        8d
nginx        ClusterIP   10.108.95.67     <none>        443/TCP        8d
registry     ClusterIP   10.105.119.236   <none>        5000/TCP       8d
secondapp    NodePort    10.111.26.8      <none>        80:32000/TCP   7h
```

**2. 2つ目のアプリケーション用のYAMLファイルを作成します。以下の例では、シェルへのアクセスを許可するが、それ以上のことはできないシンプルなイメージ、busyboxを使用している。コンテナだけでなく、ポッドにもrunAsUserを追加することにします。**
```
student@cp: ̃$ cd $HOME/app2
```
```
student@cp: ̃/app2$ kubectl get svc secondapp -o yaml > oldservice.yaml
```
```
student@cp: ̃/app2$ cat oldservice.yaml
```
```
student@cp: ̃/app2$ kubectl delete svc secondapp


service "secondapp" deleted
```

**3. secondapp podを作成し、実行されていることを確認します。前回のデプロイメントとは異なり、このアプリケーションはポッドとして実行されています。YAMLの出力を見て、デプロイメントがどのように見えるかを比較対照してください。ステータスセクションはおそらく最も大きなコントラストを持っています。**
```
student@cp: ̃/app2$ vim newservice.yaml
```

![Chap6-1](/uploads/626e1843fc64ce5a9195e0b6ea162ac0/Chap6-1.png)

[newservice.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/newservice.yaml)
