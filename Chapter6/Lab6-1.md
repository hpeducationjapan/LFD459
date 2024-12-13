# 課題6.1: Pod とコンテナのセキュリティコンテキストの設定

**Working with Security: Overview**  
この演習では、simpleapp の YAML ファイルが長くなって読みづらくなってきたので、新しいアプリケーションのセキュリティ機能を実装します。Kubernetes のアーキテクチャでは、より小さく、分離され、一時的な複数のアプリケーションが連動することが好まれます。私たちは、それを模倣して演習を続けていきます。  

この演習では、2 つの新しいアプリケーションを作成します。1 つは、ホストノードへのアクセスを制限しますが、エンコードされたデータにアクセスできるようにします。もう 1 つは、ネットワーク セキュリティ ポリシーを使用して、デフォルトで全てへのアクセスが許可された Kubernetes のポリシーから、大半へのアクセスが拒否されたネットワークに移行する予定です。まず、Pod とコンテナの セキュリティコンテキストを設定し、次に Secret の作成と消費を行い、最後にネットワークセキュリティポリシーを設定することにします。

**1. まず、2 つ目のアプリケーションのために新しいディレクトリを作成します。そのディレクトリに移動します。**
```
student@cp: ̃$ mkdir $HOME/app2
```
```
student@cp: ̃$ cd $HOME/app2/
```

**2. 2 つ目のアプリケーション用の YAML ファイルを作成します。以下の例では、シェルへのアクセスを許可しますが、それ以上のことはできないシンプルなイメージ、busybox を使用しています。コンテナだけでなく、Pod にも runAsUser を追加することにします。**
```
student@cp: ̃/app2$ vim second.yaml
```
![Chap6-1](/uploads/a020b0632e8ff02502cd7fe3d6684b34/Chap6-1.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/second.yaml)

**3. secondapp の Pod を作成し、実行されていることを確認します。前回の Deployment とは異なり、このアプリケーションは Podとして実行されています。YAML の出力を見て、Deployment がどのように見えるかを比較してください。ステータスセクションにはおそらく最も大きな違いがあるでしょう。**
```
student@cp: ̃/app2$ kubectl create -f second.yaml

pod/secondapp created
```
```
student@cp: ̃/app2$ kubectl get  pod secondapp

NAME        READY     STATUS    RESTARTS   AGE
secondapp   1/1       Running   0          21s
```
```
student@cp: ̃/app2$ kubectl get pod secondapp -o yaml

apiVersion: v1
kind: Pod
metadata:
  annotations:
    cni.projectcalico.org/containerID: f706f1c343de8749cb687db40....
    cni.projectcalico.org/podIP: 192.168.158.97/32
    cni.projectcalico.org/podIPs: 192.168.158.97/32
  creationTimestamp: "2021-05-03T21:23:12Z"
  name: secondapp
<output_omitted>
```

**4. Pod 内で Bourne シェルを実行します。シェルや他のプロセスのユーザー ID を確認しましょう。Pod ではなく、コンテナの設定が表示されるはずです。これにより、1 つの Pod 内の複数のコンテナで、必要に応じて UID をカスタマイズすることができます。Pod 内のコンテナは 1 つだけなので、-c busy オプションを使用する必要はありません。**
```
student@cp: ̃/app2$ kubectl exec -it secondapp -- sh
```

**[コンテナ内]**
```
/ $ ps aux

PID   USER       TIME   COMMAND
1     2000       0:00   sleep 3600
8     2000       0:00   sh
12    2000       0:00   ps aux
```

**5. ここで、カーネルのケーパビリティをチェックします。次のステップでは、これらの値を変更します。**

**[コンテナ内]**
```
/ $ grep Cap /proc/1/status

CapInh: 0000000000000000
CapPrm: 0000000000000000
CapEff: 0000000000000000
CapBnd: 00000000a80425fb
CapAmb: 0000000000000000
```
```
/ $ exit
```

**[コンテナ内ここまで]**

**6. ケーパビリティのシェルラッパーツールである capsh コマンドを使用して、出力をデコードします。いくつかのステップで出力を表示し、比較することになります。コンマで区切られた いくつかつのケーパビリティのようなものがリストアップされていることに注意してください。これらは、今後のバージョンで変更される可能性があります。また、cap_net_admin と cap_sys_timeは含まれていません。**
<br>
※WARNINGはここでは無視してかまいません※  
```
student@cp: ̃/app2$ capsh --decode=00000000a80425fb
WARNING: libcap needs an update (cap=40 should have a name).
0x00000000a80425fb=cap_chown,cap_dac_override,cap_fowner,cap_fsetid,cap_kill,cap_setgid,cap_setuid,cap_setpcap,cap_net_bind_service,cap_net_raw,cap_sys_chroot,cap_mknod,c
```

**7. YAML ファイルを編集して、コンテナの新しいケーパビリティを追加します。ケーパビリティは、完全な root アクセスを許可することなく、特定の昇格した特権を付与することができます。ここでは、インターフェイス、ルーティング、およびその他のネットワーク設定を許可するために、NET_ADMIN を設定します。また、システムクロックの設定を可能にする SYS_TIME も設定します。カーネル機能の詳細については、以下ををご覧ください。https://github.com/torvalds/linux/blob/master/include/uapi/linux/capability.h
Pod が完全に終了し、その後の Pod を作成できるようになるまで、最大で 1 分かかることがあります。**
```
student@cp: ̃/app2$ kubectl delete pod secondapp

"secondapp" deleted
```
```
student@cp: ̃/app2$ vim second.yaml
```

![Chap6-2](/uploads/99f6f00c6106fac4dfef53fbbce1ffb7/Chap6-2.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/second-2.yaml)

**8. 再度 Pod を作成します。コンテナ内でシェルを実行し、/proc/1/statusの下にある Cap の設定を確認してください。前のインスタンスと異なっているはずです。**
```
student@cp: ̃/app2$ kubectl create -f second.yaml

pod/secondappcreated
```
```
student@cp: ̃/app2$ kubectl exec -it secondapp -- sh
```
**[コンテナ内]**
```
/$ grep Cap /proc/1/status

CapInh: 0000000000000000
CapPrm: 0000000000000000
CapEff: 0000000000000000
CapBnd: 00000000aa0435fb
CapAmb: 0000000000000000
```
```
/$ exit
```

**[コンテナ内ここまで]**


**9. 出力をもう一度デコードします。インスタンスには 16 個のカンマ区切りのケーパビリティが表示されていることに注意してください。cap_net_admin が cap_sys_time と同様に表示されています。**
```
student@cp: ̃/app2$ capsh --decode=00000000aa0435fb
WARNING: libcap needs an update (cap=40 should have a name).
0x00000000aa0435fb=cap_chown,cap_dac_override,cap_fowner,cap_fsetid,cap_kill,cap_setgid,cap_setuid,cap_setpcap,cap_net_bind_service,cap_net_admin,cap_net_raw,cap_sys_chroot,cap_sys_time,cap_mknod,cap_audit_write,cap_setfcap
```

<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Lab6-2.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

