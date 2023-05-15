# 課題4.7: カスタムリソース定義について調べる

**1. 現在クラスタ内にあるCRDを表示する**
```
student@cp: ̃$ kubectl get crd


AMECREATED AT
bgpconfigurations.crd.projectcalico.org2021-10-13T04:57:12Z
bgppeers.crd.projectcalico.org2021-10-13T04:57:12Z
blockaffinities.crd.projectcalico.org2021-10-13T04:57:12Z
clusterinformations.crd.projectcalico.org2021-10-13T04:57:12Z
felixconfigurations.crd.projectcalico.org2021-10-13T04:57:12Z
globalnetworkpolicies.crd.projectcalico.org2021-10-13T04:57:13Z
globalnetworksets.crd.projectcalico.org2021-10-13T04:57:13Z
hostendpoints.crd.projectcalico.org2021-10-13T04:57:13Z
ipamblocks.crd.projectcalico.org2021-10-13T04:57:13Z
ipamconfigs.crd.projectcalico.org2021-10-13T04:57:13Z
ipamhandles.crd.projectcalico.org2021-10-13T04:57:13Z
ippools.crd.projectcalico.org2021-10-13T04:57:13Z
kubecontrollersconfigurations.crd.projectcalico.org   2021-10-13T04:57:14Z
networkpolicies.crd.projectcalico.org2021-10-13T04:57:14Z
networksets.crd.projectcalico.org2021-10-13T04:57:14Z
serviceprofiles.linkerd.io2021-10-13T05:00:28Z
trafficsplits.split.smi-spec.io2021-10-13T05:00:28Z
```

**2. IPPools CRDを詳しく見てみる。**
```
student@cp: ̃$ kubectl get crd ippools.crd.projectcalico.org -o yaml


....
spec:
conversion:
strategy: 
Nonegroup: crd.projectcalico.org
names:
kind: IPPoollist
Kind: IPPoolList
plural: ippools
singular: ippool
scope: Clusterversions:- name: v1....
```

**3. この新しく宣言されたリソースが存在するかどうかを表示します。**
```
student@cp: ̃$ kubectl get IPPool


NAME                  AGE
default-ipv4-ippool   11h
```

**4. リソースの詳細なビューを取ります。IP情報は、クラスタが使用しているエフェメラルポッドIPと一致する必要があることに注意してください。**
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
vxlanMode: 
Neverkind: 
Listmetadata:....

```

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter4/Lab4-8.md)
