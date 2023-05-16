# 課題6.1: PodとコンテナのSecurityContextの設定

**セキュリティと連携する概要**  
このラボでは、simpleappのYAMLファイルが長くなって読みづらくなってきたので、新しいアプリケーションのセキュリティ機能を実装します。Kubernetesのアーキテクチャは、より小さく、分離され、一時的なアプリケーションが一緒に働くことを好む。私たちは、演習でそれを模倣し続けます。  
この演習では、2つの新しいアプリケーションを作成します。1つは、ホストノードへのアクセスを制限しますが、エンコードされたデータにアクセスできるようにします。もう1つは、ネットワークセキュリティポリシーを使用して、デフォルトの全アクセスのKubernetesポリシーから、ほとんど閉じたネットワークに移行する予定です。まず、ポッドとコンテナのセキュリティコンテキストを設定し、次にシークレットの作成と消費を行い、最後にネットワークセキュリティポリシーを設定する予定です。

**1. まず、2つ目のアプリケーションのために新しいディレクトリを作成します。そのディレクトリに移動します。**
```
student@cp: ̃$ mkdir $HOME/app2
```
```
student@cp: ̃$ cd $HOME/app2/
```

**2. 2つ目のアプリケーション用のYAMLファイルを作成します。以下の例では、シェルへのアクセスを許可するが、それ以上のことはできないシンプルなイメージ、busyboxを使用している。コンテナだけでなく、ポッドにもrunAsUserを追加することにします。**
```
student@cp: ̃/app2$ vim second.yaml
```
![Chap6-1](/uploads/a020b0632e8ff02502cd7fe3d6684b34/Chap6-1.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/second.yaml)

**3. secondapp podを作成し、実行されていることを確認します。前回のデプロイメントとは異なり、このアプリケーションはポッドとして実行されています。YAMLの出力を見て、デプロイメントがどのように見えるかを比較対照してください。ステータスセクションはおそらく最も大きなコントラストを持っています。**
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
cni.projectcalico.org/podIPs: 192.168.158.97/32creation
Timestamp: "2021-05-03T21:23:12Z"
name: secondapp
<output_omitted>
```

**4. Pod内でBourneシェルを実行する。シェルや他のプロセスのユーザーIDを確認する。Podではなく、コンテナの設定が表示されるはずです。これにより、1つのPod内の複数のコンテナで、必要に応じてUIDをカスタマイズすることができます。Pod内のコンテナは1つだけなので、-c busyオプションを使用する必要はない。**
```
student@cp: ̃/app2$ kubectl exec -it secondapp -- sh
```

**[コンテナ内]**
```
/ $ ps aux


PID   USER     TIME  COMMAND
1   2000        0:00   sleep 3600
8   2000        0:00   sh
12   2000       0:00   ps aux
```

**5. ここで、カーネルの能力をチェックします。次のステップでは、これらの値を変更します。**

**[コンテナ内]**
```
/ $ grep Cap /proc/1/status


CapInh:        00000000000005fb
CapPrm:        0000000000000000
CapEff:        0000000000000000
CapBnd:        00000000000005fb
CapAmb:        0000000000000000
```
```
/ $ exit
```

**[コンテナ内ここまで]**

**6. ケイパビリティ・シェル・ラッパー・ツールであるcapshコマンドを使用して、出力をデコードします。いくつかのステップで出力を表示し、比較することになります。コンマで区切られた9つのケイパビリティのようなものがリストアップされていることに注意してください。この数は、将来のバージョンで変更される可能性があります。**
```
student@cp: ̃/app2$ capsh --decode=00000000000005fb


0x00000000000005fb=cap_chown,cap_dac_override,cap_fowner,cap_fsetid,cap_kill,cap_setgid,cap_setuid,cap_setpcap,cap_net_bind_service
```

**7. YAML ファイルを編集して、コンテナの新しいケイパビリティを追加します。ケイパビリティは、完全な root アクセスを許可することなく、特定の昇格した特権を付与することができます。ここでは、インターフェイス、ルーティング、およびその他のネットワーク設定を許可するために、NET ADMINを設定します。また、システムクロックの設定を可能にするSYS TIMEも設定します。カーネル機能の詳細については、こちらをご覧ください： https://github.com/torvalds/linux/blob/master/include/uapi/linux/capability.h
ポッドが完全に終了し、将来のポッドを作成できるようになるまで、最大で1分かかることがあります。**
```
student@cp: ̃/app2$ kubectl delete pod secondapp


"secondapp" deleted
```
```
student@cp: ̃/app2$vim second.yaml
```

![Chap6-2](/uploads/99f6f00c6106fac4dfef53fbbce1ffb7/Chap6-2.png)

[second.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Labfiles/second-2.yaml)

**8. 再度Podを作成します。コンテナ内でシェルを実行し、/proc/1/statusの下にあるCapの設定を確認します。前のインスタンスと異なっているはずです。**
```
student@cp: ̃/app2$ kubectl create -f second.yaml


pod/secondappcreated
```
```
student@cp: ̃/app2$kubectl exec -it secondapp -- sh
```
**[コンテナ内]**
```
/$ grep Cap /proc/1/status


CapInh:        00000000020015fb
CapPrm:        0000000000000000
CapEff:        0000000000000000
CapBnd:        00000000020015fb
CapAmb:        0000000000000000
```
```
/$ exit
```

**[コンテナ内ここまで]**


**9. 出力をもう一度デコードしてください。インスタンスには16個のカンマ区切りの機能が表示されていることに注意してください。cap net adminはcap sys timeと同様に表示されています。**
```
student@cp: ̃/app2$ capsh --decode=00000000020015fb


0x00000000020015fb=cap_chown,cap_dac_override,cap_fowner,cap_fsetid,cap_kill,cap_setgid,cap_setuid,cap_setpcap,cap_net_bind_service,cap_net_admin,cap_sys_timeV2023-02-28© Copyright the Linux Foundation 2023. All rights reserved.
```

<br>
[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.26/-/blob/main/Chapter6/Lab6-2.md)

