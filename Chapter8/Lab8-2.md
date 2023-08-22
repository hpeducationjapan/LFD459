# 課題8.2: YAMLファイルの更新

API は、オブジェクトが成熟し、新しい機能や設定が追加されるにつれて、変化し続けています。その結果、以前のバージョンの
Kubernetes で動作していた YAML は、API の廃止に伴い更新が必要になることがあります。


**1. コースの tarball からbrokendeploy.yamlファイルを探します。Kubernetes のいくつかのリリースの前に動作した、Deploymentを作成してみてください。現在のオブジェクトが必要とするものを理解するために、コマンドラインから新しいデプロイメントを作成します。デプロイして Pod が実行できるようになるまで、壊れた Deployment の YAML を編集します。**
```
student@cp: ̃$ find $HOME -name brokendeploy.yaml
```
```
student@cp: ̃$ cp <path_from_above> .
```
```
student@cp: ̃$ kubectl create -f brokendeploy.yaml
```

<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter8/Lab8-3.md)

