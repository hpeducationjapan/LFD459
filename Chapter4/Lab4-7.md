# 課題4.7:  CustomResourceDefinition の探索


**1. 現在クラスター内にある CRD を表示します**
```
student@cp: ̃$ kubectl get crd


AMECREATED                                            AT
bgpconfigurations.crd.projectcalico.org               2021-10-13T04:57:12Z
bgppeers.crd.projectcalico.org                        2021-10-13T04:57:12Z
blockaffinities.crd.projectcalico.org                 2021-10-13T04:57:12Z
clusterinformations.crd.projectcalico.org             2021-10-13T04:57:12Z
felixconfigurations.crd.projectcalico.org             2021-10-13T04:57:12Z
globalnetworkpolicies.crd.projectcalico.org           2021-10-13T04:57:13Z
globalnetworksets.crd.projectcalico.org               2021-10-13T04:57:13Z
hostendpoints.crd.projectcalico.org                   2021-10-13T04:57:13Z
ipamblocks.crd.projectcalico.org                      2021-10-13T04:57:13Z
ipamconfigs.crd.projectcalico.org                     2021-10-13T04:57:13Z
ipamhandles.crd.projectcalico.org                     2021-10-13T04:57:13Z
ippools.crd.projectcalico.org                         2021-10-13T04:57:13Z
kubecontrollersconfigurations.crd.projectcalico.org   2021-10-13T04:57:14Z
networkpolicies.crd.projectcalico.org                 2021-10-13T04:57:14Z
networksets.crd.projectcalico.org                     2021-10-13T04:57:14Z
serviceprofiles.linkerd.io                            2021-10-13T05:00:28Z
trafficsplits.split.smi-spec.io                       2021-10-13T05:00:28Z
```

**2. IPPools CRD を詳しく見てみます。**
```
student@cp: ̃$ kubectl get crd ippools.crd.projectcalico.org -o yaml


....
spec:
  conversion:
    strategy: None
  group: crd.projectcalico.org
  names:
    kind: IPPoollist
    plural: ippools
    singular: ippool
  scope: Cluster
  versions:
  - name: v1
....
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
