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
student@cp: ̃$ kubectl get ciliumnodes

NAME          CILIUMINTERNALIP   INTERNALIP        AGE
set0-cp       10.0.1.92          160.251.214.232   5h2m
set0-worker   10.0.0.105         160.251.206.46    5h2m
```
```
student@cp: ̃$ kubectl get cn

NAME          CILIUMINTERNALIP   INTERNALIP        AGE
set0-cp       10.0.1.92          160.251.214.232   5h2m
set0-worker   10.0.0.105         160.251.206.46    5h2m
```

**4. リソースの詳細なビューを表示します。**
```
student@cp: ̃$ kubectl get ciliumnodes -o yaml

・・・・
    name: set0-cp
    ownerReferences:
    - apiVersion: v1
      kind: Node
      name: set0-cp
      uid: 7d319fe8-87d6-401e-ad9d-7c976403a630
    resourceVersion: "13497"
    uid: eb589028-a167-4a92-b348-5a162047fd46
  spec:
    addresses:
    - ip: 160.251.214.232
      type: InternalIP
    - ip: 10.0.1.92
      type: CiliumInternalIP
    alibaba-cloud: {}
    azure: {}
    bootid: 621c42e5-3dd5-44cb-a0c4-b9ade1878a38
    encryption: {}
    eni: {}
    health:
      ipv4: 10.0.1.230
    ingress: {}
    ipam:
      podCIDRs:
      - 10.0.1.0/24
      pools: {}
  status:
    alibaba-cloud: {}
    azure: {}
    eni: {}
    ipam:
      operator-status: {}
・・・・
```

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter4/Lab4-8.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)
