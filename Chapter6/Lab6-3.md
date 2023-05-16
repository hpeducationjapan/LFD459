# 課題6.3: ServiceAccountsを操作する

ServiceAccountを使用して、クラスタの役割や、特定のHTTP動詞を使用する能力を割り当てることができます。このセクションでは、新しいServiceAccountを作成し、シークレットを表示するためのアクセス権を付与します。

**1. まず、デフォルトのネームスペースとすべてのネームスペースのシークレットを表示します。**
```
student@cp: ̃/app2$ cd
```
```
student@cp: ̃$ kubectl get secrets


NAMETYPEDATA   AGE
default-token-c4rdg   kubernetes.io/service-account-token   3      4d16h
lfsecretOpaque1      6m5s
```
```
student@cp: ̃$kubectl get secrets --all-namespaces


NAMESPACENAMETYPEDATA   AGE
default       default-token-c4rdgkubernetes.io/service-account-token   3      4d16h
kube-public   default-token-zqzbgkubernetes.io/service-account-token   3      4d16h
kube-system   attachdetach-controller-token-wxzvckubernetes.io/service-account-token   3      4d16h
<output_omitted>
```

**2. 各エージェントがAPIサーバーとやりとりするために、シークレットを使用していることがわかります。ここでは、アクセス権を持つ新しいServiceAccountを作成することにします。**
```
student@cp: ̃$ vim serviceaccount.yaml
```

![Chap6-5](/uploads/241a875027cf763871ab4fdae55446c8/Chap6-5.png)

[serviceaccount.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/serviceaccount.yaml)

```
student@cp: ̃$ kubectl create -f serviceaccount.yaml


serviceaccount/secret-access-sa created
```
```
student@cp: ̃$ kubectl get serviceaccounts


NAMESECRETS   AGE
default1         1d17h
secret-access-sa   1         34s
```

**3. では、クラスタ全体で許可される実際のアクションをリストアップするClusterRoleを作成します。構文を見るために、既存のロールを見てみましょう。**
```
student@cp: ̃$ kubectl get clusterroles


NAME                                                      AGE
admin                                                     1d17h
calico-cni-plugin                                         1d17h
calico-kube-controllers                                   1d17h
cluster-admin                                             1d17h
<output_omitted>
```

**4. 管理者の詳細を表示し、cluster-adminと比較します。adminは特定のアクションが許可されていますが
cluster-admin には、すべてのアクションを許可するメタ文字 '*' があります。**
```
student@cp: ̃$ kubectl get clusterroles admin -o yaml


<output_omitted>
```
```
student@cp: ̃$ kubectl get clusterroles cluster-admin -o yaml


<output_omitted>
```

**5. 上記の出力の一部を用いて、独自のファイルを作成します。**
```
student@cp: ̃$ vim clusterrole.yaml
```

![Chap6-6](/uploads/572431523562af9831d51f1afbcbf6ad/Chap6-6.png)

[clusterrole.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/clusterrole.yaml)

**6. 新しいClusterRoleを作成し、検証します。**
```
student@cp: ̃$ kubectl create -f clusterrole.yaml


clusterrole.rbac.authorization.k8s.io/secret-access-cr created
```
```
student@cp: ̃$ kubectl get clusterrole secret-access-cr -o yaml


apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
creationTimestamp: 2018-10-18T19:27:24Z
name: secret-access-cr
<output_omitted>
```

**7. ここで、ロールをアカウントにバインドします。roleRef:を使用する別のYAMLファイルを作成します。**
```
student@cp: ̃$ vim rolebinding.yaml
```

![Chap6-7](/uploads/ad34787088a5cb2afa73367f77f0f808/Chap6-7.png)

[rolebinding.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/rolebinding.yaml)

**8. 新しいRoleBindingを作成し、検証します。**
```
student@cp: ̃$ kubectl create -f rolebinding.yaml


rolebinding.rbac.authorization.k8s.io/secret-rb created
```
```
student@cp: ̃$ kubectl get rolebindings


NAME AGE
secret-rb   17s
```

**9. secondapp podを表示し、現在のserviceAccountをgrepしてください。デフォルトのアカウントを使用していることに注意してください。**
```
student@cp: ̃$ kubectl get pod secondapp -o yaml |grep serviceAccount


serviceAccount: default
serviceAccountName: default
- serviceAccountToken:
```

**10. second.yamlファイルを編集し、serviceAccountの利用を追加します。**
```
student@cp: ̃$ vim $HOME/app2/second.yaml
```

![Chap6-8](/uploads/9d3ba638f5933c21da243f151130af9a/Chap6-8.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/second-4.yaml)

**11. secondappポッドがまだ稼働している場合は削除し、再度作成します。serviceAccountは、もはやServiceAccountではありません。
のデフォルトになります。**
```
student@cp: ̃$ kubectl delete pod secondapp ; kubectl create -f $HOME/app2/second.yaml


pod "secondapp" deleted
pod/secondapp created
```
```
student@cp: ̃$ kubectl get pod secondapp -o yaml | grep serviceAccount


serviceAccount: secret-access-sa
serviceAccountName: secret-access-sa
- serviceAccountToken:
```

<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Lab6-4.md)
