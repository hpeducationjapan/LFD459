# 課題6.5: Testing the Policy

**1. さて、ingress と egress の両方をテストしたので、NetworkPolicy を実装します。**
```
student@cp: ̃/app2$ kubectl create -f $HOME/app2/allclosed.yaml

networkpolicy.networking.k8s.io/deny-defaultcreated
```

**2. もう一度、ingress と egress のテストを使用してください。このあとの 4 つのうち 3 つは最終的にタイムアウトするはずです。まず、クラスターの外からテストを始めてみて、待ちくたびれたら中断してください。**
```
[user@laptop  ̃]$ curl http://35.184.219.5:32000

curl:(7) Failed to connect to 35.184.219.5 port 
32000: Connection timed out
```

**3. そして、ホストからコンテナへテストします。**
```
student@cp: ̃/app2$ curl http://10.97.96.75:80

curl: (7) Failed to connect to 10.97.96.75 port 80: Connection timed out
```

**4. 次に、egress をテストします。コンテナからコンテナへは、フィルターが Pod の外側にあるため動作するはずです。次に、外部のWeb ページへの egress をテストしてください。最終的にタイムアウトするはずです。**
```
student@cp: ̃/app2$ kubectl exec -it -c busy secondapp -- sh
```

**[コンテナ内]**
```
/$ nc -vz 127.0.0.1 80

127.0.0.1 (127.0.0.1:80) open
```
```
/$ nc -vz www.linux.com 80

nc: bad address'www.linux.com'
```
```
/$ exit
```

**[コンテナ内ここまで]**

**5. NetworkPolicy を更新し、Egress の行をコメントアウトします。その後、ポリシーを置き換えます。**
```
student@cp: ̃/app2$ vim $HOME/app2/allclosed.yaml
```

![Chap6-15](/uploads/8779cf3829a3a1a6a80c0ac70f20a248/Chap6-15.png)

[allclosed.yam](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/%20allclosed-2.yaml)

```
student@cp: ̃/app2$ kubectl replace -f $HOME/app2/allclosed.yaml

networkpolicy.networking.k8s.io/deny-default replaced
```

**6. 外部サイトへの egress のアクセスをテストします。ログインした状態でコンテナ内の eth0 の IP アドレスを取得します。この IPは以下の例では192.168.55.91 となっていますが、異なる場合があります。**
```
student@cp: ̃/app2$ kubectl exec -it -c busy secondapp -- sh
```
**[コンテナ内]**
```
/ $ nc -vz www.linux.com 80

www.linux.com (151.101.185.5:80) open
```
```
/ $ ip a

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
      valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
      valid_lft forever preferred_lft forever
2: tunl0@NONE: <NOARP> mtu 1480 qdisc noop qlen 1000
    link/ipip 0.0.0.0 brd 0.0.0.0
4: eth0@if59: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 qdisc noqueue
    link/ether 1e:c8:7d:6a:96:c3 brd ff:ff:ff:ff:ff:ff
    inet 192.168.55.91/32 scope global eth0
      valid_lft forever preferred_lft forever
    inet6 fe80::1cc8:7dff:fe6a:96c3/64 scope link
      valid_lft forever preferred_lft forever
```
```
/ $ exit
```

**[コンテナ内ここまで]**

**7. ここで、nginx コンテナのみへの ingress を許可するセレクタを追加します。eth0 の範囲から IP を使用します。**
```
student@cp: ̃/app2$ vim $HOME/app2/allclosed.yaml
```

![Chap6-16](/uploads/437a3c8cb6571788d0bdeb3cdd38a3ea/Chap6-16.png)

[allclosed.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/allclosed-3.yaml)

**8. ポリシーを再作成し、その構成を確認します。**
```
student@cp: ̃/app2$ kubectl replace -f $HOME/app2/allclosed.yaml

networkpolicy.networking.k8s.io/deny-default replaced
```
```
student@cp: ̃/app2$ kubectl get networkpolicy

NAME           POD-SELECTOR     AGE
deny-default   <none>           3m2s
```
```
student@cp: ̃/app2$ kubectl get networkpolicy -o yaml

apiVersion: v1
items:
- apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
<output_omitted>
```

**9. コンテナへのアクセスは、curl と ping の両方でテストし、使用する IP アドレスは、コンテナのIP アドレスを使います。ping を使うには iputils-ping などのインストールが必要な場合があります。**
<br>
※ServiceのCluster-IPを指定するとpingは失敗します※
```
student@cp: ̃/app2$ curl http://192.168.55.91

<!DOCTYPEhtml>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```
```
student@cp: ̃/app2$ping -c5 192.168.55.91

PING 192.168.55.91 (192.168.55.91) 56(84) bytes of data.
64 bytes from 192.168.55.91: icmp_seq=1 ttl=63 time=1.11 ms
64 bytes from 192.168.55.91: icmp_seq=2 ttl=63 time=0.352 ms
64 bytes from 192.168.55.91: icmp_seq=3 ttl=63 time=0.350 ms
64 bytes from 192.168.55.91: icmp_seq=4 ttl=63 time=0.359 ms
64 bytes from 192.168.55.91: icmp_seq=5 ttl=63 time=0.295 ms

--- 192.168.55.91 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4054ms
rtt min/avg/max/mdev = 0.295/0.495/1.119/0.312 ms
```

**10. ポート80 の TCP トラフィックのイングレスのみを許可するようにポリシーを更新し、テストしてください。curlはうまくいくはずですがPingは失敗するはずです。ports の項目は、数行上の from の項目と同じ並びにします。**
```
student@cp: ̃/app2$ vim $HOME/app2/allclosed.yaml
```

![Chap6-17](/uploads/a54c27e8e6c27a1767870daa45271525/Chap6-17.png)

[allclosed.yaml](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Labfiles/allclosed-4.yaml)

```
student@cp: ̃/app2$ kubectl replace -f $HOME/app2/allclosed.yaml

networkpolicy.networking.k8s.io/deny-default replaced
```
```
student@cp: ̃/app2$ curl http://192.168.55.91

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<output_omitted>
```

**11. 5 回の Ping はすべて失敗し、受信はゼロになるはずです。**
```
student@cp: ̃/app2$ ping -c5 192.168.55.91

PING 192.168.55.91 (192.168.55.91) 56(84) bytes of data.

--- 192.168.55.91 ping statistics ---
5 packets transmitted, 0 received, 100% packet loss, time 4098m
```

**12. レジストリや他の Pod にアクセスしたい場合に備えて、default-deny ポリシーを削除しておくとよいでしょう。**
```
student@cp: ̃/app2$ kubectl delete networkpolicies deny-default

networkpolicy.networking.k8s.io "deny-default" deleted
```

<br>

[Next](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31/-/blob/main/Chapter6/Lab6-6.md)


[Top](https://gitlab.com/hpe-education-japan/kubernetes-for-application-developers-1.31)

