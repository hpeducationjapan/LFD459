# 課題8.2: YAMLファイルの更新

API は、オブジェクトが成熟し、新しい機能や設定が追加されるにつれて、変化し続けています。その結果、以前のバージョンの
Kubernetes で動作していた YAML は、API の廃止に伴い更新が必要になることがあります。


**1. コースの tarball からbrokendeploy.yamlファイルを探します。以前のKubernetes バージョンでは動作した、Deploymentを作成してみてください。現在のオブジェクトが必要とする項目を理解するために、コマンドラインから新しいデプロイメントを作成してみて下さい。その後 Pod が実行できるようになるまで、壊れた Deployment の YAML を編集します。**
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

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter8/Lab8-3.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

