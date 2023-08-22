# 課題6.3: ServiceAccount を操作する

ServiceAccount を使用して、クラスターの役割や、特定の HTTP 動詞を使用する能力を割り当てることができます。このセクションでは、新しい ServiceAccount を作成し、Secret を表示するためのアクセス権を付与します。

**1. まず、デフォルトの Namespace とすべての Namespace の Secret を表示します**
```
student@cp: ̃/app2$ cd
```
```
student@cp: ̃$ kubectl get secrets

NAME                  TYPE     DATA   AGE
lfsecret              Opaque   1      6m5s
```
```
student@cp: ̃$kubectl get secrets --all-namespaces

NAMESPACE   NAME                   TYPE                          DATA AGE
default     lfsecret               Opaque                        1    69s
kube-system bootstrap-token-j6r4vk bootstrap.kubernetes.io/token 7    58m

<output_omitted>
```

**2. 各エージェントが API サーバーとやりとりするために、Secret を使用していることがわかります。ここでは、アクセス権を持つ新しい ServiceAccount を作成することにします。**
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

NAME             SECRETS AGE
default          0       1d17h
secret-access-sa 0       34s
```

**3. では、クラスター全体で許可される実際のアクションをリストアップする ClusterRole を作成します。構文を見るために、既存の Role を見てみましょう。**
```
student@cp: ̃$ kubectl get clusterroles


NAME                                                      AGE
admin                                                     1d17h
calico-cni-plugin                                         1d17h
calico-kube-controllers                                   1d17h
cluster-admin                                             1d17h
<output_omitted>
```

**4. admin の詳細を表示し、cluster-admin と比較します。admin は特定のアクションが許可されていますがcluster-admin には、すべてのアクションを許可するメタ文字’*’ があります。**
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

**6. 新しいClusterRole を作成し、検証します。**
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

**7. ここで、Role をアカウントにバインドします。roleRef: を使用する別の YAML ファイルを作成します。**
```
student@cp: ̃$ vim rolebinding.yaml
```

![Chap6-7](/uploads/ad34787088a5cb2afa73367f77f0f808/Chap6-7.png)

[rolebinding.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/rolebinding.yaml)

**8. 新しいRoleBinding を作成し、検証します。**
```
student@cp: ̃$ kubectl create -f rolebinding.yaml


rolebinding.rbac.authorization.k8s.io/secret-rb created
```
```
student@cp: ̃$ kubectl get rolebindings


NAME        AGE
secret-rb   17s
```

**9. secondapp Pod を表示し、現在のserviceAccount を grep します。default のアカウントを使用していることに注意してください。**
```
student@cp: ̃$ kubectl get pod secondapp -o yaml |grep serviceAccount


serviceAccount: default
serviceAccountName: default
- serviceAccountToken:
```

**10. second.yamlファイルを編集し、serviceAccount の利用を追加します。**
```
student@cp: ̃$ vim $HOME/app2/second.yaml
```

![Chap6-8](/uploads/9d3ba638f5933c21da243f151130af9a/Chap6-8.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/second-4.yaml)

**11. secondapp Pod がまだ稼働している場合は削除し、再度作成します。serviceAccount は、もはやdefault ではありません。**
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
