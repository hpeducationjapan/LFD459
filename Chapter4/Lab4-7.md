# 課題4.7:  CustomResourceDefinition の探索


**1. 現在クラスター内にある CRD を表示します**
```
student@cp: ̃$ kubectl get crd


NAME                                         CREATED AT
ciliumcidrgroups.cilium.io                   2025-01-06T01:47:55Z
ciliumclusterwidenetworkpolicies.cilium.io   2025-01-06T01:47:56Z
ciliumendpoints.cilium.io                    2025-01-06T01:47:55Z
ciliumexternalworkloads.cilium.io            2025-01-06T01:47:55Z
ciliumidentities.cilium.io                   2025-01-06T01:47:55Z
ciliuml2announcementpolicies.cilium.io       2025-01-06T01:47:55Z
ciliumloadbalancerippools.cilium.io          2025-01-06T01:47:55Z
ciliumnetworkpolicies.cilium.io              2025-01-06T01:47:56Z
ciliumnodeconfigs.cilium.io                  2025-01-06T01:47:55Z
ciliumnodes.cilium.io                        2025-01-06T01:47:56Z
ciliumpodippools.cilium.io                   2025-01-06T01:47:55Z
```

**2. ciliumnodes.cilium.io CRD を詳しく見てみます。**
```
student@cp: ̃$ kubectl get crd ciliumnodes.cilium.io -o yaml

・・・・
spec:
  conversion:
    strategy: None
  group: cilium.io
  names:
    categories:
    - cilium
    kind: CiliumNode
    listKind: CiliumNodeList
    plural: ciliumnodes
    shortNames:
    - cn
    - ciliumn
    singular: ciliumnode
・・・・
```

**3. この新しく宣言されたリソースが存在するかどうかを表示します。**
```
student@cp: ̃$ kubectl get IPPool


NAME                  AGE
default-ipv4-ippool   11h
```

**4. リソースの詳細なビューを表示します。IP 情報は、クラスターが使用しているエフェメラル Pod の IP と一致する必要があることに注意してください。**
```
student@cp: ̃$ kubectl get IPPool -o yaml


....
    uid: 0640c9e5-25f0-40f8-9c36-1d9be26a2516
  spec:
    blockSize: 26
    cidr: 192.168.0.0/16
    ipipMode: Always
    natOutgoing: true
    nodeSelector: all()
    vxlanMode: Never
kind: List
metadata:
....

```

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Lab4-8.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)
